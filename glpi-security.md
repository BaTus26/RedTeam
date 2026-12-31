Subject: Possible higher-severity scope of #26908 — Config secrets + full User PII disclosure via embedded dashboard, reachable with only a Self-Service-scoped token

Hello GLPI Security Team,

Upfront disclosure: this is the same root cause already filed publicly as issue #26908 and fixed by PR #26909 (merged 2026-12-26 into `11.0/bugfixes`, not yet in a released version at the time of my testing). I am not claiming a new independent vulnerability. I'm sending this by email rather than commenting on the public issue because what I confirmed goes beyond the `Contract` example used there — it reaches `Config` and `User` — which your own SECURITY.md lists as always email-worthy regardless of itemtype ("disclosure of secrets"), and I wanted to give you the chance to reassess severity on the underlying issue before it's closed as fully resolved by #26909 alone.

## Setup

- Affected version: GLPI 12.0.3. Confirmed via `sudo -u www-data php bin/console --version` → `GLPI CLI 12.0.3`.
- Install type: native/package install (not the official `glpi/glpi` Docker image), Apache 2.4.66 on Ubuntu, MariaDB 11.8.6-MariaDB.
- Confirmed stock, unmodified, no plugins: `ls -lah plugins/` and `ls -lah marketplace/` both empty; `SHOW TABLES LIKE 'glpi_plugins'` exists but the table itself is empty.
- Preconditions / attacker privileges: a dashboard embed token scoped to a **Self-Service** profile (`profiles_id=4`, `users_id=2`). No authenticated session was active when the request was sent (no `Cookie` header in the request). Account privileges were unchanged before/after sending the request — the embed route does not require or create a login session.

## Description

Same root cause as #26908: `Widget::searchShowList()` (`src/Glpi/Dashboard/Widget.php`) accepts `args[itemtype]` directly from client-controlled request parameters on the `embed=1` AJAX route (`ajax/dashboard.php`) and passes it to `Search::showList()` without verifying `$itemtype::canView()`. `Grid::getCardHtml()` also does not check that `args[widgettype]` matches the `widgettype` actually declared for `card_id`. This is fixed by PR #26909.

What this report additionally confirms, which the public issue's `Contract` example does not demonstrate:

1. **`args[itemtype]=Config`** renders the entire `glpi_configs` table (context `core`) with no redaction. The legacy Search engine never calls `Config::unsetUndisclosedFields()`/`isUndisclosedConfig()` (that call only exists in the legacy REST API and the HL API), so on any instance where SMTP/OAuth credentials are populated, this endpoint would disclose `smtp_passwd`, `smtp_oauth_client_secret`, `smtp_oauth_refresh_token`, etc. in plain text.
   - On my test instance those specific fields happened to be empty. I confirmed the table is read in full regardless, via a direct DB check:
     ```sql
     SELECT name, CASE WHEN value IS NOT NULL AND TRIM(value) != '' THEN 'NON-EMPTY' ELSE 'EMPTY' END AS status
     FROM glpi_configs WHERE name LIKE '%smtp%' OR name LIKE '%oauth%' ORDER BY name;
     ```
     Result: `smtp_check_certificate`, `smtp_max_retries`, `smtp_mode`, `smtp_oauth_options`, `smtp_port`, `smtp_retry_time` were NON-EMPTY and were rendered by the dashboard card; `smtp_host`, `smtp_oauth_client_id/secret`, `smtp_oauth_provider`, `smtp_oauth_refresh_token`, `smtp_passwd`, `smtp_sender`, `smtp_username` were EMPTY on this instance. The point is the read itself is unrestricted and unredacted — whatever is populated is returned.
2. **`args[itemtype]=User`** renders the full user directory — Login, Last name, Emails, Phone, Active — for every user, regardless of the requester's actual rights on `User`.
3. Both of the above were obtained using only a **Self-Service-level embed token**, with the browser not authenticated at all (no session cookie). Per your own PR convention (Unauthenticated → None, Self-Service → Low, standard interface → High), this places the attacker privilege at **Low at most**, not "any logged-in profile."

## Vulnerable code (cited against public GLPI source, not just my own paraphrase)

**1. The injection point — `Item::cleanCardOptions()` does not strip `itemtype`/`s_criteria`.**
Per #26908's own technical write-up: *"Item::cleanCardOptions() should strip itemtype and s_criteria alongside url and data"* — i.e. today it only unsets `url` and `data` from client-supplied `card_options`, leaving `itemtype` and `s_criteria` as attacker-controlled values that flow straight into the card-rendering pipeline (`ajax/dashboard.php -> Grid::getCardHtml() -> Widget::searchShowList()`).

**2. The missing check — `Widget::searchShowList()` never validates the itemtype.**
Again per #26908: *"Widget::searchShowList(): Passes $p['itemtype'] directly to Search::manageParams() and Search::showList() without verifying is_a($itemtype, \CommonDBTM::class, true) or $itemtype::canView()."* This is the exact mechanism I exploited above by setting `args[itemtype]=Config` and `args[itemtype]=User`.

**3. Why `Config` specifically renders secrets in full — `Config::canViewItem()` has no auth check of its own, and GLPI's standard secret-redaction mechanism is never invoked on this path.**

`Config::canViewItem()` (`src/Config.php`), current source:
```php
public function canViewItem(): bool
{
    if (
        isset($this->fields['context'])
        && (
            in_array($this->fields['context'], ['core', 'inventory'], true) // GLPI config contexts
            || Plugin::isPluginActive($this->fields['context'])
        )
    ) {
        return true;
    }
    return false;
}
```
This only checks the row's `context` column — there is no session/right check at all, so once `Widget::searchShowList()` fails to gate on `canView()` for an arbitrary itemtype, `Config` rows pass this check unconditionally for anyone.

GLPI's actual redaction mechanism, `Config::unsetUndisclosedFields()`, only strips a value when the row's `name` is in the static list `Config::$undisclosedFields`, which is documented as:
```
public static array $undisclosedFields = ['proxy_passwd', 'smtp_passwd']
```
and the function itself:
```php
static public function unsetUndisclosedFields(&$fields) {
    if (isset($fields['context']) && isset($fields['name'])) {
        if ($fields['context'] == 'core' && in_array($fields['name'], self::$undisclosedFields)) {
            unset($fields['value']);
        } else {
            $fields = Plugin::doHookFunction('undiscloseConfigValue', $fields);
        }
    }
}
```
Two things worth flagging to you directly:
- This function is only ever invoked from the API layer (e.g. `src/Glpi/Api/API.php`), never from `Search::showList()`/the legacy Search engine — so the `searchShowList` dashboard path bypasses this redaction entirely, which is what let my test request render `glpi_configs.value` for every row, unfiltered.
- Separately, and regardless of the above: `Config::$undisclosedFields` itself only lists `proxy_passwd` and `smtp_passwd` — it does not include `smtp_oauth_client_secret` or `smtp_oauth_refresh_token`. So even on the one code path that *does* call this redaction (the API), those two OAuth fields would still come back in plaintext today. You may want to track that as a separate, smaller follow-up regardless of how #26908/#26909 is scored.

## Exploit Scenario

Environment: GLPI 12.0.3, clean/default configuration, no plugins (confirmed above).

Actual request sent, unauthenticated browser (no session cookie), using only a Self-Service-scoped embed token:

```
GET /ajax/dashboard.php?action=get_card&embed=1&token=5f97e3dc-b9ce-5432-9059-273517a58fcb&dashboard=central&entities_id=0&is_recursive=1&profiles_id=4&users_id=2&card_id=bn_count_Computer&args[widgettype]=searchShowList&args[itemtype]=User&args[color]=%23FAFAFA&args[s_criteria][0][field]=5&args[s_criteria][0][searchtype]=contains&args[s_criteria][0][value]=&args[limit]=1000 HTTP/1.1
Host: 192.168.126.119
Accept-Language: en-US,en;q=0.9
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
```

Result: HTTP 200, HTML table rendering every user's Login, Last name, Emails, Phone, Active status.

Repeating the same request with `args[itemtype]=Config&args[s_criteria][0][field]=1` instead of `User`/field `5` returns the full `glpi_configs` dump. I cross-checked the returned rows against the direct SQL query above (`SELECT id, name, context, value FROM glpi_configs WHERE context='core' ORDER BY id ASC`) and the row order/content matched, confirming the dashboard card is reading the live table with no filtering by `name` or redaction of `value`.

PoC (raw request/response for both `itemtype=User` and `itemtype=Config`) available on request — happy to attach as files rather than paste further raw output here.

## Recommendation

No additional fix should be needed beyond #26909 (adding the `canView()`/allow-list check closes the itemtype-confusion path entirely). As defense-in-depth against any future callsite that forgets a `canView()` check the way `Widget::searchShowList()` did, I'd suggest also having the legacy Search engine call `Config::unsetUndisclosedFields()` (or equivalent) before rendering `Config::value`, the same way the REST and HL APIs already do — so a `Config` value is never rendered raw regardless of which code path reaches it.

GitHub username: BaTus26
Credit as: b3t4

Best regards,
b3t4
