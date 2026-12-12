# Meta Muse OAuth from WhatsApp — consent succeeds but the token endpoint receives no POST

[Español](README.es.md) · [Original report in Spanish](informe.pdf) · Orquestala engineering team · December 12, 2026

Seeing a 400 after consent? **Check which endpoint returned it first.** In our case, the user had submitted the consent form twice. The token endpoint received zero requests in nearly 25 minutes.

| Stage | What Orquestala observed |
|---|---|
| Before | Consent POST → 303. Four seconds later, another form POST → 400. |
| After | Consent POST → HTML page with status 200. About two seconds after consent, token exchange → 200. |
| WhatsApp verification | The connector read the catalog and an authorized project. The account holder confirmed the tasks and due dates matched. |

## What we changed

We kept the consent POST, including origin, session and CSRF checks, and consumed each decision once. For the pilot client accepting HTML, the server returned a 200 page. The browser then started a fresh GET navigation to the callback. Other clients kept the 303.

The server built the destination from the exact registered redirect URI validated for this client. Approval added a single-use code and the original state. Cancellation returned an authorization error without issuing a code. We kept PKCE S256 and used the original redirect_uri during the exchange.

This illustrative template requires automatic HTML attribute escaping. Generate a fresh nonce per response and authorize it in the CSP header. Never use a browser-supplied destination directly.

```html
<a id="return" href="{{ validatedCallbackUrl }}">Return to Muse</a>
<script nonce="{{ nonce }}">
  window.location.replace(document.getElementById("return").href);
</script>
```

The link works manually if the script does not run. The page loaded no external resources. Here is an example CSP for this standalone page alongside the cache and referrer headers.

```http
Cache-Control: no-store
Referrer-Policy: no-referrer
Content-Security-Policy: default-src 'none'; script-src 'nonce-{{ nonce }}'; base-uri 'none'; frame-ancestors 'none'
```

## Verification checklist

1. With a test receiver, verify intact code and state, exactly one exchange and an authorized read.
2. Cancel and confirm zero exchanges. Resubmit a consumed decision and check that no new code is issued.
3. Run separate tests with a changed redirect URI at exchange time and the original URI. We observed 400 and 200 respectively.
4. Use dummy markers to check access logs and proxy warnings on interrupted responses. One warning retained a marker even after access log filtering in our test.
5. In production, correlate time, method, route category and status. Keep query strings, sensitive headers and potentially sensitive diagnostics out of logs. Verify an authorized read in WhatsApp.

## Limits

A public request showed agent.meta.ai redirecting to muse.ai. We observed a form policy blocking the second hop in a Chrome test. Without a trace from the phone, the original cause remains open. We verified one account and one on-demand query. We did not test automated notifications.

[Kaia’s MuseMail report](https://www.kaiaz.me/blog/2026-10-04-the-reviewer-in-the-empty-restaurant.html) inspired this test. We did not confirm missing_user in our incident.

[PKCE · RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) · [OAuth security · RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)
