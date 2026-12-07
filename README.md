# Meteroid Go SDK

The official Go SDK for [Meteroid](https://meteroid.com), the open-source billing and pricing platform. Meteroid manages subscriptions, usage-based billing and metering, invoicing and revenue analytics; this library calls its REST API and verifies its webhooks, against Meteroid Cloud (`https://api.meteroid.com`) or a self-hosted instance.

[Website](https://meteroid.com) · [Documentation](https://docs.meteroid.com) · [API reference](https://docs.meteroid.com/api-reference) · [Meteroid on GitHub](https://github.com/meteroid-oss/meteroid)

Requires Go 1.24 or later.

This is the SDK of Meteroid's API v2 (`/api/v2`), from 1.0.0. The API v1 SDK is maintained on the [`v1` branch](https://github.com/meteroid-oss/meteroid-go/tree/v1), released as 0.x.

```sh
go get github.com/meteroid-oss/meteroid-go
```

Every method of the API is listed in [api.md](api.md).

## Usage

```go
import meteroid "github.com/meteroid-oss/meteroid-go"

client := meteroid.New("your-api-key", nil)

addOn, err := client.AddOns().Retrieve(ctx, "id_or_code")
if err != nil {
	return err
}
fmt.Println(addOn)
```

Every API area hangs off the client as an accessor method, and every method takes a
`context.Context` first. Required parameters are arguments; optional ones go in an options struct
whose fields are pointers (`meteroid.Ptr(v)`), `nil` to send none. Request bodies are
structs of the package:

```go
cancellationReasonRecorded, err := client.CancellationFlow().SubmitReason(ctx, "id", meteroid.CancellationReasonInput{Reason: "reason"}, nil)
```

Models keep the properties this SDK version does not know in `ExtraFields`, and send them back.

### Environment

`New("", nil)` reads the token from `METEROID_API_KEY`, and `METEROID_BASE_URL`
overrides the default server. Explicit arguments win:
`meteroid.New(token, &meteroid.Options{ServerURL: "https://..."})`. When the API
declares no server, `meteroid.DefaultServerURL` is empty and every call fails with a
`*RequestError` naming both settings until one of them is set.

### Errors

Every error is a `meteroid.SDKError`. A non-2xx response is an `*meteroid.APIError`,
whose `Body` is the error body decoded as the schema the operation declares (else plain JSON);
a timeout is a `*TimeoutError`, a failed connection a `*TransportError`, an undecodable response a
`*DecodeError`:

```go
_, err := client.AddOns().Retrieve(ctx, "id_or_code")
var apiErr *meteroid.APIError
switch {
case errors.Is(err, meteroid.ErrNotFound):
	// ...
case errors.As(err, &apiErr):
	log.Printf("status %d, request %s", apiErr.StatusCode, apiErr.RequestID())
}
```

### Pagination

A list method returns its first page, a `*meteroid.AddOnsListPage`. The page embeds
the decoded `AddOnList` response, so its fields read directly on the page, and holds its
`Items`; `HasNextPage()` and `NextPage(ctx)` step to the next page, nil after the last one. A
response field named like one of these members stays reachable through the embedded response,
`page.AddOnList`:

```go
page, err := client.AddOns().List(ctx, nil)
for page != nil && err == nil {
	// page.NextCursor, page.Items, page.HasNextPage()
	page, err = page.NextPage(ctx)
}
```

Its `...AutoPaging` twin returns an `*AutoPager[T]` over every item, fetching further pages on
demand:

```go
for addOn, err := range client.AddOns().ListAutoPaging(ctx, nil).All() {
	if err != nil {
		return err
	}
	fmt.Println(addOn)
}
```

Without `range`, loop on the pager's `Next()`, read `Current()`, then check `Err()`.

### Downloads

Binary responses come as a `*BinaryResponse`, returned once the headers arrive: an
`io.ReadCloser` over the body as it streams in, with its `Header`. Close it, or read it whole:

```go
file, err := client.CreditNotes().DownloadPdf(ctx, "id")
if err != nil {
	return err
}
data, err := file.Bytes() // or io.Copy(dst, file), or file.WriteToFile(path), then Close
```

The timeout covers the wait for the headers, then each read, not the whole download.

### Raw responses

`WithResponseInto` gives the `*http.Response` of a call, for its status and headers:

```go
var resp *http.Response
addOn, err := client.AddOns().Retrieve(ctx, "id_or_code", meteroid.WithResponseInto(&resp))
log.Print(resp.Header.Get("X-Request-Id"))
```

### Retries and timeouts

Connection errors, timeouts, 408, 429 and 5xx responses are retried twice with jittered backoff,
honoring `Retry-After` and `retry-after-ms`, when the request is idempotent or carries an
`Idempotency-Key`, and 429 responses of every request. Each attempt times out after `DefaultTimeout`.
`Options` sets them for the client (`MaxRetries`, `Timeout`), and request options for one call:
`meteroid.WithMaxRetries(0)`, `meteroid.WithTimeout(time.Minute)`,
`meteroid.WithIdempotencyKey(key)`, `meteroid.WithHeader(name, value)`.
`meteroid.WithQuery(name, value)` and `meteroid.WithJSONSet(path, value)` send a
parameter or body property this SDK version does not know yet.
`Options.Logger` logs every attempt at debug level.

```go
addOn, err := client.AddOns().Retrieve(ctx, "id_or_code", meteroid.WithMaxRetries(0), meteroid.WithTimeout(5*time.Second))
```

- Source: https://github.com/meteroid-oss/meteroid-go
- License: Apache-2.0

_Generated by [perseid](https://github.com/meteroid-oss/perseid)._
