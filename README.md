# Zscaler PAC Playbook
### Proxy Configuration, Traffic Steering, Routing Logic, Bypass Rules, Real-World Scenarios and Troubleshooting

> A comprehensive technical reference for understanding, developing, analysing and troubleshooting Proxy Auto-Configuration (PAC) files, with practical applications in Zscaler Internet Access (ZIA) environments.

![Cover](PAC/Cover.png) <br/>

---

# Table of Contents

1. Introduction to PAC Files
2. PAC File Architecture and Traffic Flow
3. Understanding PAC File Structure
4. PAC Syntax and JavaScript Fundamentals
5. PAC Functions and Methods
6. Conditional Logic and Matching Techniques
7. PAC Return Directives
8. Proxy Selection and Traffic Steering
9. Domain, Hostname and IP-Based Routing
10. Country, Location and Time-Based Conditions
11. Zscaler PAC File Implementation
12. Real-World PAC File Scenarios
13. Advanced PAC Logic and Rule Precedence
14. PAC File Exceptions and Bypass Mechanisms
15. PAC vs Other Zscaler Traffic Forwarding Methods
16. PAC File Deployment and Configuration
17. PAC File Testing and Debugging
18. Troubleshooting and Common Issues
19. Security Considerations and Best Practices
20. Frequently Asked Questions
21. Glossary
22. References and Further Reading

---

# 1. Introduction to PAC Files

## 1.1 What is a PAC File?

A Proxy Auto-Configuration (PAC) file is a JavaScript-based configuration file that determines how a web browser or other PAC-compatible application should route outgoing requests.

It instructs the client whether a particular destination should:

- Connect directly to the destination.
- Connect through a specified proxy server.
- Connect through an alternative proxy server.
- Use a predefined proxy fallback sequence.

Rather than manually configuring a proxy for every destination, a PAC file dynamically evaluates the requested URL and hostname and returns the appropriate routing instruction.

PAC files are commonly used in enterprise environments to implement centralized proxy configuration, traffic steering, domain-based bypasses and proxy selection.

## 1.2 Why are PAC Files Used?

In enterprise environments, different destinations may require different routing paths.

For example:

| Destination | Expected Routing |
|---|---|
| Public internet websites | Zscaler proxy |
| Internal corporate applications | DIRECT |
| Approved bypass domains | DIRECT |
| Specific business applications | Dedicated proxy |
| Unavailable primary proxy | Configured fallback |

A PAC file automates these decisions.

## 1.3 PAC File and Zscaler

In a Zscaler Internet Access (ZIA) deployment, a PAC file can be used to direct browser traffic towards Zscaler's cloud proxy infrastructure.

It can also define exceptions where traffic should bypass the explicitly configured proxy.

**Important distinction:** A PAC file determines proxy selection. It does not independently implement ZIA security policies such as URL Filtering, Cloud App Control, Firewall or SSL Inspection.

Those policies are evaluated by Zscaler when applicable traffic reaches the ZIA service.

---

![PAC File Architecture](PAC/PAC_File_Architecture.png) <br/>

# 2. PAC File Architecture and Traffic Flow

## 2.1 Basic PAC Architecture

A typical PAC-based proxy deployment involves the following components:

1. **Client Endpoint:** The user's workstation or device.
2. **Browser/Application:** Generates requests to external or internal destinations.
3. **PAC File:** Evaluates the destination and determines the appropriate routing instruction.
4. **Proxy Server:** Receives requests routed through the configured proxy.
5. **Destination Server:** The requested website or application.

## 2.2 Zscaler PAC Traffic Flow

In a simplified ZIA Explicit Proxy deployment:

1. The user opens a website.
2. The browser evaluates the configured PAC file.
3. The PAC function `FindProxyForURL()` evaluates the URL and hostname.
4. The function returns a routing instruction.
5. If the result is `PROXY`, the browser establishes a connection to the configured Zscaler proxy endpoint.
6. ZIA processes the request according to applicable security policies.
7. The request proceeds to the destination if permitted.

If the PAC function returns `DIRECT`, the browser attempts to connect directly to the destination instead of using the specified proxy.

Whether that direct connection is subsequently intercepted by another forwarding mechanism depends on the enterprise network architecture.

## 2.3 Understanding the FindProxyForURL Function

Every conventional PAC file uses the following entry-point function:

```javascript
function FindProxyForURL(url, host) {

    // Proxy selection logic

}
```

The function receives two arguments:

| Argument | Description |
|---|---|
| `url` | Complete URL requested by the client. |
| `host` | Hostname extracted from the requested URL. |

Example:

```javascript
function FindProxyForURL(url, host) {

    if (shExpMatch(host, "*.google.com")) {
        return "DIRECT";
    }

    return "PROXY proxy.example.com:80";
}
```

Here, requests matching the specified hostname pattern are directed to a direct connection. All other requests use the configured proxy.

---

# 3. Understanding PAC File Structure

## 3.1 Basic Structure

A PAC file generally consists of:

- Function declaration.
- Variable definitions.
- Conditional statements.
- Matching functions.
- Return directives.

Example:

```javascript
function FindProxyForURL(url, host) {

    var proxy = "PROXY proxy.example.com:80";

    if (isPlainHostName(host)) {
        return "DIRECT";
    }

    if (shExpMatch(host, "*.example.com")) {
        return "DIRECT";
    }

    return proxy;
}
```

## 3.2 Variables

Variables store values that can be reused throughout the function.

```javascript
var proxy = "PROXY proxy.example.com:80";
var domain = "example.com";
var internalIP = "192.168.1.10";
```

## 3.3 Comments

Single-line comments:

```javascript
// This is a single-line comment.
```

Multi-line comments:

```javascript
/*
This is a
multi-line comment.
*/
```

Comments are useful for documenting routing decisions and explaining why specific destinations are bypassed.

## 3.4 Return Statement

The `return` statement determines the routing instruction provided to the browser.

```javascript
return "DIRECT";
```

or:

```javascript
return "PROXY proxy.example.com:80";
```

Once a matching condition returns a value, the function exits. Subsequent rules are not evaluated.

This behaviour makes rule ordering particularly important.

---

# 4. PAC Syntax and JavaScript Fundamentals

PAC files use JavaScript syntax, although compatibility considerations mean that traditional JavaScript constructs are generally preferred.

## 4.1 Conditional Statements

### IF

Executes a block when the condition evaluates to true.

```javascript
if (shExpMatch(host, "*.example.com")) {
    return "DIRECT";
}
```

### IF-ELSE

Provides an alternative execution path.

```javascript
if (shExpMatch(host, "*.example.com")) {
    return "DIRECT";
}
else {
    return "PROXY proxy.example.com:80";
}
```

### IF-ELSE IF

Evaluates multiple conditions sequentially.

```javascript
if (shExpMatch(host, "*.internal.com")) {
    return "DIRECT";
}
else if (shExpMatch(host, "*.external.com")) {
    return "PROXY proxy.example.com:80";
}
else {
    return "DIRECT";
}
```

## 4.2 Logical Operators

| Operator | Meaning | Example |
|---|---|---|
| `&&` | AND | A && B |
| `||` | OR | A || B |
| `!` | NOT | !A |
| `==` | Equality | A == B |
| `!=` | Inequality | A != B |
| `>` | Greater than | A > B |
| `<` | Less than | A < B |
| `>=` | Greater than or equal | A >= B |
| `<=` | Less than or equal | A <= B |

### AND Operator

Both conditions must be true.

```javascript
if (
    shExpMatch(host, "*.example.com") &&
    shExpMatch(host, "*.internal.com")
) {
    return "DIRECT";
}
```

This particular example will not match a normal hostname because the same hostname cannot ordinarily satisfy both unrelated suffix patterns.

### OR Operator

At least one condition must be true.

```javascript
if (
    shExpMatch(host, "*.host1.xyz") ||
    shExpMatch(host, "*.host2.xyz")
) {
    return "DIRECT";
}
```

### NOT Operator

Reverses the result of a condition.

```javascript
if (!isPlainHostName(host)) {
    return "PROXY proxy.example.com:80";
}
```

### Combining AND and OR

```javascript
if (
    shExpMatch(host, "*.host1.xyz") &&
    (
        shExpMatch(host, "*.host2.xyz") ||
        shExpMatch(host, "*.host3.xyz")
    )
) {
    return "DIRECT";
}
```

Parentheses determine how conditions are grouped.

---

# 5. PAC Functions and Methods

PAC provides several predefined helper functions that can be used to evaluate hostnames, network addresses, dates and other attributes.

## 5.1 Hostname and Domain Functions

### shExpMatch()

Matches a string against a shell-expression-style wildcard pattern.

Syntax:

```javascript
shExpMatch(str, shexp)
```

Example:

```javascript
if (shExpMatch(host, "*.google.com")) {
    return "DIRECT";
}
```

Common wildcard patterns:

| Pattern | Purpose |
|---|---|
| `*.example.com` | Matches subdomains of example.com. |
| `www.example.com` | Matches the specified hostname. |
| `api.*.com` | Matches hostnames following the pattern. |
| `*example*` | Matches strings containing example. |

**Important:** `*.example.com` should not be assumed to match the apex hostname `example.com`.

If both are required:

```javascript
if (
    shExpMatch(host, "example.com") ||
    shExpMatch(host, "*.example.com")
) {
    return "DIRECT";
}
```

### dnsDomainIs()

Checks whether a hostname ends with a specified domain string.

Syntax:

```javascript
dnsDomainIs(host, domain)
```

Example:

```javascript
if (dnsDomainIs(host, ".example.com")) {
    return "DIRECT";
}
```

For the apex domain and its subdomains:

```javascript
if (
    host == "example.com" ||
    dnsDomainIs(host, ".example.com")
) {
    return "DIRECT";
}
```

### localHostOrDomainIs()

Checks whether a hostname matches a specified hostname or its fully qualified domain form.

Syntax:

```javascript
localHostOrDomainIs(host, hostdom)
```

Example:

```javascript
if (localHostOrDomainIs(host, "server.example.com")) {
    return "DIRECT";
}
```

### isPlainHostName()

Checks whether a hostname contains no domain component.

Example:

```javascript
if (isPlainHostName(host)) {
    return "DIRECT";
}
```

Useful for internal short hostnames.

## 5.2 DNS Functions

### dnsResolve()

Resolves a hostname to an IP address.

```javascript
var ip = dnsResolve(host);
```

Example:

```javascript
var ip = dnsResolve(host);

if (ip == "192.168.1.10") {
    return "DIRECT";
}
```

### isResolvable()

Checks whether a hostname can be resolved through DNS.

```javascript
if (isResolvable(host)) {
    return "PROXY proxy.example.com:80";
}
```

**Consideration:** DNS-based PAC functions may introduce additional resolution overhead and dependencies. Their behaviour can also vary depending on the client environment.

## 5.3 IP Address Functions

### isInNet()

Checks whether an IP address belongs to a specified network.

Syntax:

```javascript
isInNet(host, pattern, mask)
```

Example:

```javascript
if (isInNet(host, "192.168.1.0", "255.255.255.0")) {
    return "DIRECT";
}
```

For a hostname, implementations may resolve the hostname before evaluating the network condition.

### myIpAddress()

Returns the IP address associated with the client's host as determined by the PAC implementation.

Example:

```javascript
var clientIP = myIpAddress();
```

Useful for client-network-based routing.

**Note:** Multi-homed systems, VPNs and endpoint network changes can affect the address returned.

## 5.4 Date and Time Functions

### weekdayRange()

Checks whether the current day falls within a specified range.

```javascript
if (weekdayRange("MON", "FRI")) {
    return "PROXY proxy.example.com:80";
}
```

### timeRange()

Checks whether the current time falls within a specified time range.

```javascript
if (timeRange(9, 17)) {
    return "PROXY proxy.example.com:80";
}
```

### dateRange()

Checks whether the current date falls within a specified range.

```javascript
if (dateRange(1, "JAN", 31, "DEC")) {
    return "DIRECT";
}
```

Date and time helpers support additional argument formats, including optional GMT-based evaluation.

**Important:** These functions evaluate the PAC execution environment's date and time, not a user's geographical location.

---

# 6. Conditional Logic and Matching Techniques

Understanding matching behaviour is essential when writing complex PAC rules.

## 6.1 Single Host Matching

```javascript
if (shExpMatch(host, "portal.example.com")) {
    return "DIRECT";
}
```

Only the specified hostname pattern is targeted.

## 6.2 Multiple Host Matching

```javascript
if (
    shExpMatch(host, "portal.example.com") ||
    shExpMatch(host, "mail.example.com") ||
    shExpMatch(host, "vpn.example.com")
) {
    return "DIRECT";
}
```

## 6.3 Domain and Subdomain Matching

```javascript
if (
    host == "example.com" ||
    dnsDomainIs(host, ".example.com")
) {
    return "DIRECT";
}
```

This covers both the root domain and subdomains.

## 6.4 Multiple Conditions with AND

```javascript
if (
    shExpMatch(host, "*.example.com") &&
    shExpMatch(url, "https://*")
) {
    return "PROXY proxy.example.com:80";
}
```

Both conditions must be satisfied.

## 6.5 Multiple Conditions with OR

```javascript
if (
    shExpMatch(host, "*.example.com") ||
    shExpMatch(host, "*.example.net")
) {
    return "DIRECT";
}
```

Either matching condition is sufficient.

## 6.6 Excluding a Specific Host

```javascript
if (
    shExpMatch(host, "*.example.com") &&
    !shExpMatch(host, "restricted.example.com")
) {
    return "DIRECT";
}
```

This matches the specified domain pattern while excluding the particular hostname.

## 6.7 Nested Conditions

```javascript
if (shExpMatch(host, "*.example.com")) {

    if (shExpMatch(host, "secure.example.com")) {
        return "PROXY secure-proxy.example.com:80";
    }

    return "DIRECT";
}
```

Nested conditions are useful when a broad domain rule requires more specific exceptions.

---

# 7. PAC Return Directives

The return value tells the client how to handle the connection.

## 7.1 DIRECT

```javascript
return "DIRECT";
```

Instructs the client to connect directly to the destination without using the proxy specified by that PAC decision.

Typical use cases:

- Internal applications.
- Approved proxy bypasses.
- Specific network destinations.
- Direct connectivity requirements.

## 7.2 PROXY

```javascript
return "PROXY proxy.example.com:80";
```

Instructs the client to use the specified HTTP proxy.

Example:

```javascript
return "PROXY gateway.example.com:80";
```

## 7.3 HTTPS

```javascript
return "HTTPS proxy.example.com:443";
```

Specifies an HTTPS proxy connection where supported by the client.

This should not be confused with HTTPS destination websites.

## 7.4 SOCKS

```javascript
return "SOCKS proxy.example.com:1080";
```

Specifies a SOCKS proxy.

Other commonly recognised variants include:

```javascript
return "SOCKS4 proxy.example.com:1080";
```

```javascript
return "SOCKS5 proxy.example.com:1080";
```

Support depends on the PAC implementation and client.

## 7.5 Multiple Proxy Servers

PAC supports ordered proxy alternatives.

```javascript
return "PROXY proxy1.example.com:80; PROXY proxy2.example.com:80";
```

The client attempts the first proxy and may try the next if the first is unavailable.

## 7.6 Proxy with DIRECT Fallback

```javascript
return "PROXY proxy.example.com:80; DIRECT";
```

This allows direct connection if the proxy cannot be used.

**Security warning:** A DIRECT fallback may allow traffic to bypass the intended proxy inspection path. It should only be configured when explicitly approved by the organisation.

## 7.7 Return Directive Comparison

| Directive | Function |
|---|---|
| `DIRECT` | Direct connection |
| `PROXY` | HTTP proxy |
| `HTTPS` | HTTPS proxy |
| `SOCKS` | SOCKS proxy |
| `SOCKS4` | SOCKS4 proxy |
| `SOCKS5` | SOCKS5 proxy |

---

# 8. Proxy Selection and Traffic Steering

Traffic steering is the process of determining which network path should be used for a particular request.

## 8.1 Basic Proxy Steering

```javascript
function FindProxyForURL(url, host) {

    if (isPlainHostName(host)) {
        return "DIRECT";
    }

    return "PROXY gateway.example.com:80";
}
```

## 8.2 Domain-Based Steering

```javascript
function FindProxyForURL(url, host) {

    if (
        shExpMatch(host, "*.internal.example.com") ||
        shExpMatch(host, "*.corp.example.com")
    ) {
        return "DIRECT";
    }

    return "PROXY gateway.example.com:80";
}
```

## 8.3 Multiple Proxy Selection

```javascript
function FindProxyForURL(url, host) {

    if (shExpMatch(host, "*.region1.example.com")) {
        return "PROXY proxy-region1.example.com:80";
    }

    if (shExpMatch(host, "*.region2.example.com")) {
        return "PROXY proxy-region2.example.com:80";
    }

    return "PROXY proxy-default.example.com:80";
}
```

## 8.4 URL-Based Steering

Unlike hostname matching, URL matching can evaluate additional components such as the scheme and path.

```javascript
if (shExpMatch(url, "https://portal.example.com/*")) {
    return "PROXY proxy.example.com:80";
}
```

Remember that hostname matching is generally preferable when the requirement concerns the destination domain rather than a specific URL path.

---

# 9. Domain, Hostname and IP-Based Routing

## 9.1 Specific Domain Bypass

Requirement: Bypass the proxy for `example.com`.

```javascript
if (host == "example.com") {
    return "DIRECT";
}
```

## 9.2 Domain and All Subdomains

```javascript
if (
    host == "example.com" ||
    dnsDomainIs(host, ".example.com")
) {
    return "DIRECT";
}
```

## 9.3 Multiple Domains

```javascript
if (
    host == "example.com" ||
    host == "example.net" ||
    host == "example.org"
) {
    return "DIRECT";
}
```

## 9.4 Wildcard Domain Matching

```javascript
if (
    shExpMatch(host, "*.example.com") ||
    shExpMatch(host, "*.example.net")
) {
    return "DIRECT";
}
```

## 9.5 IP-Based Bypass

```javascript
if (isInNet(host, "10.10.10.0", "255.255.255.0")) {
    return "DIRECT";
}
```

## 9.6 Multiple Private Networks

```javascript
if (
    isInNet(host, "10.0.0.0", "255.0.0.0") ||
    isInNet(host, "172.16.0.0", "255.240.0.0") ||
    isInNet(host, "192.168.0.0", "255.255.0.0")
) {
    return "DIRECT";
}
```

This checks the commonly used private IPv4 address ranges.

**Note:** This does not cover IPv6. IPv6-aware matching requires suitable support in the PAC implementation and additional consideration of the environment.

---

# 10. Country, Location and Time-Based Conditions

These conditions require particular attention because PAC files do not automatically provide geographical context.

## 10.1 Country-Based Routing

Example:

```javascript
if (
    Country == "Country1" &&
    shExpMatch(host, "*.example.com")
) {
    return "DIRECT";
}
```

Here, `Country` is a custom variable assumed to be available in the implementation.

It is not a standard PAC argument or predefined PAC function.

A country-based rule must therefore obtain its country value through an explicitly implemented mechanism, such as a custom variable, generated configuration or another deployment-specific source.

## 10.2 Country-Based Multiple Domain Matching

```javascript
if (
    Country == "Country1" &&
    (
        shExpMatch(host, "*.host1.xyz") ||
        shExpMatch(host, "*.host2.xyz")
    )
) {
    return "DIRECT";
}
```

The routing condition is satisfied only when:

1. The country value matches `Country1`.
2. The hostname matches either `host1.xyz` or `host2.xyz` according to the specified patterns.

## 10.3 Country-Based Proxy Routing

```javascript
if (
    Country == "Country1" &&
    shExpMatch(host, "*.example.com")
) {
    return "PROXY proxy-country1.example.com:80";
}
```

This directs matching traffic through a designated proxy.

## 10.4 Client Network-Based Location Logic

```javascript
var clientIP = myIpAddress();

if (isInNet(clientIP, "10.10.0.0", "255.255.0.0")) {
    return "PROXY proxy-office.example.com:80";
}
```

This uses the client's network address as a routing condition.

It is not equivalent to geographical location detection.

## 10.5 Time-Based Routing

```javascript
if (weekdayRange("MON", "FRI") && timeRange(9, 17)) {
    return "PROXY proxy.example.com:80";
}
```

A time-based rule can be used to select different proxy paths during defined periods.

The organisation should account for the local time zone of the PAC execution environment.

---

![Zscaler Explicit Proxy Architecture](PAC/Zscaler_Explicit_Proxy_Architecture.png) <br/>

# 11. Zscaler PAC File Implementation

## 11.1 PAC Files in ZIA

Zscaler Internet Access can use PAC-based forwarding as one of its traffic-forwarding approaches.

In an Explicit Proxy deployment, the PAC file tells the browser or compatible application which proxy endpoint to use.

The proxy endpoint is responsible for receiving and forwarding the applicable traffic to the Zscaler cloud service.

## 11.2 Typical Zscaler PAC Logic

An illustrative PAC structure:

```javascript
function FindProxyForURL(url, host) {

    // Internal destinations
    if (isPlainHostName(host)) {
        return "DIRECT";
    }

    // Approved bypass destinations
    if (
        host == "internal.example.com" ||
        dnsDomainIs(host, ".internal.example.com")
    ) {
        return "DIRECT";
    }

    // Default Zscaler proxy
    return "PROXY zscaler-proxy.example.com:80";
}
```

Replace the illustrative proxy hostname and port with the actual values supplied by the organisation's Zscaler configuration.

## 11.3 ZIA and PAC File Interaction

A PAC file can determine whether a request is sent through the explicitly configured Zscaler proxy.

When the request reaches ZIA, applicable security controls may include:

- URL Filtering.
- Cloud App Control.
- Firewall policies.
- SSL Inspection.
- Advanced Threat Protection.
- Data Loss Prevention.
- Sandbox inspection.
- Other enabled security services.

The applicable controls depend on the organisation's subscription, configuration, traffic type and policy settings.

## 11.4 PAC Bypass and ZIA Visibility

Consider:

```javascript
if (shExpMatch(host, "*.example.com")) {
    return "DIRECT";
}
```

The browser is instructed to connect directly to the destination.

If no other traffic-forwarding mechanism intercepts the connection, the traffic will not traverse the ZIA Explicit Proxy path.

Consequently, it may not appear in the expected ZIA web logs.

However, a DIRECT result does not guarantee that traffic bypasses all Zscaler forwarding mechanisms. Other endpoint or network-level steering may still apply.

## 11.5 PAC and Zscaler Client Connector

Zscaler Client Connector provides endpoint integration and supports multiple traffic-forwarding configurations.

Depending on the deployment, traffic can be forwarded using mechanisms such as:

- PAC-based forwarding.
- Tunnel-based forwarding.
- Other supported forwarding profiles.

PAC and Client Connector should not be treated as interchangeable technologies.

A PAC file is a proxy-selection mechanism; Client Connector is an endpoint application capable of supporting broader traffic-steering functionality.

---

# 12. Real-World PAC File Scenarios

This section contains practical examples representing common enterprise requirements.

All hostnames, proxy addresses and custom variables are illustrative.

## Scenario 01: Bypass a Single Domain

**Requirement:** Directly connect to a particular website without using the configured proxy.

```javascript
if (host == "example.com") {
    return "DIRECT";
}
```

**Expected behaviour:** Only the specified hostname matches.

## Scenario 02: Bypass a Domain and Its Subdomains

**Requirement:** Bypass both `example.com` and its subdomains.

```javascript
if (
    host == "example.com" ||
    dnsDomainIs(host, ".example.com")
) {
    return "DIRECT";
}
```

**Expected behaviour:** Both the apex domain and subdomains match.

## Scenario 03: Bypass Multiple Domains

**Requirement:** Bypass multiple approved domains.

```javascript
if (
    shExpMatch(host, "*.host1.xyz") ||
    shExpMatch(host, "*.host2.xyz") ||
    shExpMatch(host, "*.host3.xyz")
) {
    return "DIRECT";
}
```

**Expected behaviour:** Any matching hostname is directed to a direct connection.

## Scenario 04: Route Specific Domains Through a Dedicated Proxy

**Requirement:** Use a dedicated proxy for selected business applications.

```javascript
if (
    shExpMatch(host, "*.application1.com") ||
    shExpMatch(host, "*.application2.com")
) {
    return "PROXY dedicated-proxy.example.com:80";
}
```

## Scenario 05: Country-Based Domain Bypass

**Requirement:** Bypass two domains when the country variable matches a specified value.

```javascript
if (
    Country == "Country1" &&
    (
        shExpMatch(host, "*.host1.xyz") ||
        shExpMatch(host, "*.host2.xyz")
    )
) {
    return "DIRECT";
}
```

**Expected behaviour:** Both the country condition and at least one hostname condition must match.

## Scenario 06: Country-Based Proxy Selection

**Requirement:** Use different proxy endpoints based on the configured country variable.

```javascript
if (Country == "Country1") {
    return "PROXY proxy-country1.example.com:80";
}

if (Country == "Country2") {
    return "PROXY proxy-country2.example.com:80";
}

return "PROXY proxy-default.example.com:80";
```

## Scenario 07: Bypass Internal Private IP Ranges

**Requirement:** Directly connect to destinations within specified private IPv4 ranges.

```javascript
if (
    isInNet(host, "10.0.0.0", "255.0.0.0") ||
    isInNet(host, "172.16.0.0", "255.240.0.0") ||
    isInNet(host, "192.168.0.0", "255.255.0.0")
) {
    return "DIRECT";
}
```

## Scenario 08: Internal Hostnames

**Requirement:** Bypass the proxy for single-label internal hostnames.

```javascript
if (isPlainHostName(host)) {
    return "DIRECT";
}
```

## Scenario 09: Exclude One Domain from a Broader Bypass

**Requirement:** Bypass all subdomains of `example.com` except `restricted.example.com`.

```javascript
if (
    dnsDomainIs(host, ".example.com") &&
    host != "restricted.example.com"
) {
    return "DIRECT";
}
```

**Note:** This excludes the exact hostname `restricted.example.com`. If its descendants must also be excluded, add a separate exclusion condition for that subdomain tree.

## Scenario 10: Multiple Proxy Servers with Fallback

**Requirement:** Use a secondary proxy if the primary proxy is unavailable.

```javascript
return "PROXY proxy1.example.com:80; PROXY proxy2.example.com:80";
```

## Scenario 11: Proxy with Direct Fallback

**Requirement:** Permit direct connection if both proxy options are unavailable.

```javascript
return "PROXY proxy1.example.com:80; PROXY proxy2.example.com:80; DIRECT";
```

**Security consideration:** This introduces a possible proxy bypass and should be explicitly approved.

## Scenario 12: HTTPS Website Matching

**Requirement:** Apply a particular proxy route to HTTPS requests for a specified hostname.

```javascript
if (
    shExpMatch(url, "https://*") &&
    host == "secure.example.com"
) {
    return "PROXY secure-proxy.example.com:80";
}
```

## Scenario 13: Multiple Business Domains with Different Routes

**Requirement:** Route two applications through different proxy endpoints while keeping internal destinations direct.

```javascript
function FindProxyForURL(url, host) {

    if (isPlainHostName(host)) {
        return "DIRECT";
    }

    if (shExpMatch(host, "*.application1.com")) {
        return "PROXY proxy1.example.com:80";
    }

    if (shExpMatch(host, "*.application2.com")) {
        return "PROXY proxy2.example.com:80";
    }

    return "PROXY default-proxy.example.com:80";
}
```

## Scenario 14: Country and Client Network Combination

**Requirement:** Apply a dedicated proxy route when both the configured country and client network match.

```javascript
var clientIP = myIpAddress();

if (
    Country == "Country1" &&
    isInNet(clientIP, "10.10.0.0", "255.255.0.0")
) {
    return "PROXY regional-proxy.example.com:80";
}
```

## Scenario 15: Time-Based Proxy Selection

**Requirement:** Use a specific proxy during business hours and another proxy outside business hours.

```javascript
if (
    weekdayRange("MON", "FRI") &&
    timeRange(9, 17)
) {
    return "PROXY business-proxy.example.com:80";
}

return "PROXY default-proxy.example.com:80";
```

## Scenario 16: Combined Internal Bypass and Business Routing

**Requirement:** Bypass internal domains, use dedicated proxies for selected applications, and route all other traffic through the default proxy.

```javascript
function FindProxyForURL(url, host) {

    // Internal destinations
    if (
        host == "internal.example.com" ||
        dnsDomainIs(host, ".internal.example.com") ||
        isPlainHostName(host)
    ) {
        return "DIRECT";
    }

    // Application 1
    if (shExpMatch(host, "*.application1.com")) {
        return "PROXY proxy1.example.com:80";
    }

    // Application 2
    if (shExpMatch(host, "*.application2.com")) {
        return "PROXY proxy2.example.com:80";
    }

    // Default route
    return "PROXY default-proxy.example.com:80";
}
```

## Scenario 17: Domain Exclusion with Proxy Enforcement

**Requirement:** Directly connect to approved destinations and proxy all remaining destinations.

```javascript
function FindProxyForURL(url, host) {

    if (
        host == "approved.example.com" ||
        dnsDomainIs(host, ".approved.example.com")
    ) {
        return "DIRECT";
    }

    return "PROXY proxy.example.com:80";
}
```

## Scenario 18: Direct Routing for a Specific Subnet

**Requirement:** Directly connect to an application hosted in a specific private subnet.

```javascript
if (
    isInNet(host, "10.20.30.0", "255.255.255.0")
) {
    return "DIRECT";
}
```

## Scenario 19: Multiple Conditions with Exclusions

**Requirement:** Directly connect to either of two domains, except for one restricted destination.

```javascript
if (
    (
        shExpMatch(host, "*.host1.xyz") ||
        shExpMatch(host, "*.host2.xyz")
    ) &&
    !shExpMatch(host, "restricted.host1.xyz")
) {
    return "DIRECT";
}
```

## Scenario 20: Default Zscaler Proxy Routing

**Requirement:** Send all traffic through the configured Zscaler proxy unless an approved exception matches.

```javascript
function FindProxyForURL(url, host) {

    if (isPlainHostName(host)) {
        return "DIRECT";
    }

    if (
        host == "internal.example.com" ||
        dnsDomainIs(host, ".internal.example.com")
    ) {
        return "DIRECT";
    }

    return "PROXY zscaler-proxy.example.com:80";
}
```

---

![PAC Decision Flowchart](PAC/PAC_Decision_Flowchart.png) <br/>

# 13. Advanced PAC Logic and Rule Precedence

## 13.1 Execution Order

PAC rules are evaluated sequentially.

The first condition that returns a routing instruction determines the result.

Example:

```javascript
function FindProxyForURL(url, host) {

    if (shExpMatch(host, "*.example.com")) {
        return "DIRECT";
    }

    if (shExpMatch(host, "restricted.example.com")) {
        return "PROXY proxy.example.com:80";
    }

    return "DIRECT";
}
```

The second condition is ineffective for `restricted.example.com` because the broader first condition already matches and returns.

Corrected version:

```javascript
function FindProxyForURL(url, host) {

    if (host == "restricted.example.com") {
        return "PROXY proxy.example.com:80";
    }

    if (
        host == "example.com" ||
        dnsDomainIs(host, ".example.com")
    ) {
        return "DIRECT";
    }

    return "DIRECT";
}
```

**General principle:** Place specific exceptions before broader matching rules.

![PAC Rule Evaluation](PAC/PAC_Rule_Evaluation.png) <br/>

## 13.2 Rule Precedence

A recommended logical ordering:

1. Critical exceptions.
2. Specific hostname conditions.
3. Specific application conditions.
4. Domain-level conditions.
5. Internal network conditions.
6. General routing conditions.
7. Default proxy behaviour.

This is a documentation and maintainability recommendation, not a universal requirement for every PAC file.

## 13.3 Variable Reuse

Instead of repeatedly defining proxy addresses:

```javascript
function FindProxyForURL(url, host) {

    var zscalerProxy = "PROXY zscaler-proxy.example.com:80";
    var direct = "DIRECT";

    if (isPlainHostName(host)) {
        return direct;
    }

    return zscalerProxy;
}
```

This improves readability and simplifies maintenance.

## 13.4 Case Normalisation

Hostname comparisons should account for case differences.

```javascript
host = host.toLowerCase();

if (host == "example.com") {
    return "DIRECT";
}
```

Normalising the hostname helps avoid inconsistencies in literal comparisons.

---

# 14. PAC File Exceptions and Bypass Mechanisms

## 14.1 What is a PAC Bypass?

A PAC bypass is a routing decision that instructs the client not to use the specified proxy for a particular destination.

Example:

```javascript
if (shExpMatch(host, "*.internal.example.com")) {
    return "DIRECT";
}
```

## 14.2 Common Bypass Requirements

| Requirement | Typical Logic |
|---|---|
| Internal applications | `DIRECT` |
| Specific approved domains | `DIRECT` |
| Private network destinations | `DIRECT` |
| Specific public applications | `DIRECT` |
| Unmatched destinations | Default proxy |

## 14.3 Bypass vs Security Allowlisting

These concepts should not be confused.

**PAC bypass:**

Determines whether the request uses the configured proxy.

**ZIA allowlisting:**

A policy decision made within the Zscaler service to permit applicable traffic.

A destination can be allowed by ZIA while still being proxied and inspected.

Likewise, a PAC DIRECT instruction does not mean that ZIA has explicitly approved the destination.

## 14.4 Risks of Excessive Bypass Rules

Unnecessary bypass rules can:

- Reduce traffic visibility in ZIA.
- Avoid applicable cloud security inspection.
- Create inconsistent traffic paths.
- Introduce gaps in enterprise monitoring.
- Complicate incident investigations.
- Make policy enforcement more difficult.

Bypass rules should be justified, documented and periodically reviewed.

---

![Traffic Forwarding Comparison](PAC/Traffic_Forwarding_Comparision.png) <br/>

# 15. PAC vs Other Zscaler Traffic Forwarding Methods

Zscaler supports multiple traffic-forwarding approaches. PAC-based forwarding is only one of them.

## 15.1 Comparison

| Method | Description |
|---|---|
| PAC | Uses proxy auto-configuration logic to select a proxy. |
| GRE | Uses Generic Routing Encapsulation to forward network traffic. |
| IPSec VPN | Uses an encrypted VPN tunnel for traffic forwarding. |
| Z-Tunnel 1.0 | Zscaler tunnel-based forwarding mechanism. |
| Z-Tunnel 2.0 | Updated Zscaler tunnel architecture supporting broader traffic-forwarding capabilities. |
| Explicit Proxy | Clients explicitly connect to a configured proxy. |

## 15.2 PAC vs GRE

**PAC:**

- Commonly used for browser or PAC-compatible application proxy selection.
- Evaluates destination-specific conditions.
- Can select DIRECT or PROXY.

**GRE:**

- Network-level forwarding mechanism.
- Encapsulates traffic and forwards it through a configured tunnel.
- Does not rely on browser PAC evaluation.

## 15.3 PAC vs IPSec

**PAC:** Provides application-level proxy selection instructions.

**IPSec:** Establishes an encrypted network tunnel between supported endpoints or network devices.

## 15.4 PAC vs Z-Tunnel

PAC evaluates a requested URL and hostname to select a proxy.

Z-Tunnel provides a tunnel-based forwarding mechanism for applicable traffic.

The two approaches operate differently and should be understood within the forwarding architecture configured by the organisation.

## 15.5 PAC vs Zscaler Client Connector

| PAC | Client Connector |
|---|---|
| Configuration file | Endpoint application |
| JavaScript-based routing logic | Endpoint traffic steering and service integration |
| Evaluates URL and hostname | Supports configured forwarding profiles |
| Primarily proxy selection | Broader endpoint forwarding capabilities |

---

# 16. PAC File Deployment and Configuration

## 16.1 Hosting a PAC File

PAC files are generally hosted at an accessible HTTP or HTTPS URL.

Example:

```text
https://proxy.example.com/proxy.pac
```

The URL is configured in the applicable client or browser proxy settings.

## 16.2 Windows Proxy Configuration

Windows supports automatic proxy configuration through system proxy settings.

A PAC URL can be configured through:

**Settings → Network & Internet → Proxy → Use setup script**

The PAC URL is entered in the setup script field.

## 16.3 Group Policy Deployment

Enterprise administrators can distribute proxy configuration through Group Policy, depending on the Windows and browser management configuration.

## 16.4 Browser Configuration

Browsers can obtain proxy settings through:

- Operating system proxy settings.
- Browser-managed policies.
- Explicit PAC URL configuration.
- Other supported enterprise configuration mechanisms.

## 16.5 PAC File Accessibility

Before troubleshooting routing logic, verify:

- The PAC URL is reachable.
- The file is returned successfully.
- The content is valid JavaScript.
- The client is receiving the intended version.
- The browser or application actually uses that PAC configuration.

A valid PAC file is useless if the endpoint cannot retrieve or execute it.

---

# 17. PAC File Testing and Debugging

## 17.1 Validate the Syntax

Check for:

- Missing parentheses.
- Missing curly braces.
- Missing semicolons.
- Incorrect quotation marks.
- Incorrect variable names.
- Incorrect function arguments.
- Unreachable conditions.

Example of an incorrect condition:

```javascript
if (shExpMatch(host, "*.example.com")
```

Correct version:

```javascript
if (shExpMatch(host, "*.example.com")) {
    return "DIRECT";
}
```

## 17.2 Test Matching Conditions

Create test cases for:

- Exact hostname.
- Apex domain.
- Subdomain.
- Unrelated hostname.
- IP address.
- Internal hostname.
- Non-matching country.
- Matching country.

## 17.3 Example Test Matrix

Consider:

```javascript
function FindProxyForURL(url, host) {

    if (
        host == "example.com" ||
        dnsDomainIs(host, ".example.com")
    ) {
        return "DIRECT";
    }

    return "PROXY proxy.example.com:80";
}
```

| Test Host | Expected Result |
|---|---|
| `example.com` | DIRECT |
| `www.example.com` | DIRECT |
| `api.example.com` | DIRECT |
| `example.net` | PROXY |
| `google.com` | PROXY |

## 17.4 Browser Testing

In Chromium-based browsers, inspect the applicable proxy configuration and browser networking diagnostics.

For Chrome, `chrome://net-export/` can be used to capture network diagnostic events.

For Edge, use the corresponding Chromium networking diagnostic facilities.

The exact debugging approach depends on the browser and operating system.

## 17.5 Command-Line Testing

For a direct request:

```powershell
curl.exe -v --noproxy "*" https://example.com
```

For a request through an explicitly specified proxy:

```powershell
curl.exe -v --proxy http://proxy.example.com:80 https://example.com
```

**Important:** These commands test direct and explicit proxy connectivity respectively. They do not automatically execute the PAC file.

## 17.6 PAC Testing Tools

Dedicated PAC testing tools or browser-based PAC evaluators can help evaluate `FindProxyForURL()` against test URLs.

Always verify that the tool implements the same relevant PAC functions and behaviour as the target client.

---

# 18. Troubleshooting and Common Issues

## 18.1 PAC File Not Loading

**Possible causes:**

- Incorrect PAC URL.
- DNS resolution failure.
- Network connectivity issues.
- TLS certificate problems.
- Authentication requirements.
- Hosting server unavailable.

**Checks:**

1. Verify the PAC URL.
2. Attempt to retrieve the file.
3. Check DNS resolution.
4. Inspect browser proxy configuration.
5. Check endpoint connectivity to the hosting server.

## 18.2 Unexpected DIRECT Behaviour

**Possible causes:**

- An earlier condition returns DIRECT.
- Wildcard matching is broader than expected.
- A domain was unintentionally included in a bypass.
- The wrong PAC version is being used.
- A different forwarding mechanism is handling traffic.

**Checks:**

1. Inspect the complete PAC file.
2. Review rule execution order.
3. Check hostname matching.
4. Verify the active PAC URL.
5. Determine whether the request is actually reaching the explicit proxy.

## 18.3 Unexpected Proxy Behaviour

**Possible causes:**

- The bypass condition does not match.
- The apex domain was not included.
- The hostname differs from the expected pattern.
- An earlier rule returns PROXY.
- The PAC file is outdated.

## 18.4 Proxy Connection Failure

**Possible causes:**

- Incorrect proxy hostname.
- Incorrect port.
- DNS resolution failure.
- Firewall restrictions.
- Proxy endpoint unavailable.
- Network connectivity issues.

**Checks:**

```powershell
nslookup proxy.example.com
```

```powershell
Test-NetConnection proxy.example.com -Port 80
```

These commands help validate DNS resolution and TCP connectivity.

## 18.5 Incorrect Wildcard Matching

Problematic assumption:

```javascript
shExpMatch(host, "*.example.com")
```

Expected to match:

```text
example.com
www.example.com
```

However, the wildcard pattern should not be relied upon to match the apex domain.

Better:

```javascript
if (
    host == "example.com" ||
    shExpMatch(host, "*.example.com")
) {
    return "DIRECT";
}
```

## 18.6 Incorrect Parentheses

Incorrect:

```javascript
if (shExpMatch(Country, "Country1") &&
    (shExpMatch(host, "*.host1.xyz") ||
     shExpMatch(host, "*.host2.xyz")
return "DIRECT";
```

Correct:

```javascript
if (
    shExpMatch(Country, "Country1") &&
    (
        shExpMatch(host, "*.host1.xyz") ||
        shExpMatch(host, "*.host2.xyz")
    )
) {
    return "DIRECT";
}
```

## 18.7 DNS Resolution Problems

Functions such as `dnsResolve()` and `isInNet()` can introduce DNS dependencies.

Possible issues include:

- DNS server unavailability.
- Unexpected DNS responses.
- Additional resolution latency.
- Different resolution results across network environments.

Use DNS-based matching only when necessary.

## 18.8 ZIA Logs Not Showing Expected Traffic

When traffic does not appear in the expected ZIA logs, investigate:

1. Does the PAC return DIRECT?
2. Is the browser actually using the intended PAC file?
3. Is the destination being excluded by a bypass rule?
4. Is another forwarding mechanism active?
5. Is the traffic compatible with the configured forwarding path?
6. Are you checking the correct ZIA log category and time range?

A missing log entry does not automatically prove that the PAC file is responsible.

---

# 19. Security Considerations and Best Practices

## 19.1 Avoid Unnecessary DIRECT Rules

Every DIRECT instruction should have a clear business or technical justification.

## 19.2 Avoid Unapproved Fallbacks

Do not automatically append DIRECT to every proxy chain.

A proxy failure should not silently become a security inspection bypass unless the organisation explicitly accepts that behaviour.

## 19.3 Keep Specific Rules Before General Rules

Specific exceptions should appear before broad matching rules to avoid unintended matches.

## 19.4 Prefer Readable Conditions

Avoid deeply nested and unnecessarily complicated expressions.

Readable logic is easier to audit and troubleshoot.

## 19.5 Document Every Exception

Example:

```javascript
// Business-approved bypass for internal application
if (shExpMatch(host, "*.internal.example.com")) {
    return "DIRECT";
}
```

## 19.6 Protect the PAC Hosting Infrastructure

PAC files can influence where client traffic is sent.

Therefore:

- Restrict write access.
- Use trusted hosting infrastructure.
- Protect configuration changes.
- Use HTTPS where appropriate.
- Review changes before deployment.
- Monitor unauthorised modifications.

## 19.7 Avoid Excessive DNS-Based Evaluation

Repeated DNS lookups can affect performance and introduce dependencies.

Use simple hostname matching where possible.

## 19.8 Test Before Production Deployment

Validate all matching and non-matching scenarios before distributing a PAC file to enterprise endpoints.

---

# 20. Frequently Asked Questions

### Q1. What is the difference between DIRECT and PROXY?

DIRECT instructs the client to connect without using the proxy specified by that PAC decision.

PROXY instructs the client to connect through the specified proxy server.

### Q2. Does DIRECT mean Zscaler has allowed the website?

No. DIRECT is a proxy-routing decision, not a ZIA security-policy decision.

### Q3. Can a PAC file block a website?

A PAC file can influence routing but is not a replacement for web security policy enforcement.

Use the appropriate ZIA security policies for access control.

### Q4. Can we configure multiple proxies?

Yes. PAC supports ordered proxy alternatives.

```javascript
return "PROXY proxy1.example.com:80; PROXY proxy2.example.com:80";
```

### Q5. Does PAC support wildcards?

Yes. The `shExpMatch()` function supports wildcard-based string matching.

### Q6. Does PAC automatically identify the user's country?

No. Country is not a standard PAC variable. A deployment-specific mechanism must provide the required country value.

### Q7. Can PAC identify internal IP ranges?

Yes. Functions such as `isInNet()` can be used for IPv4 network matching.

### Q8. Can PAC files work without Zscaler?

Yes. PAC is a vendor-neutral proxy auto-configuration mechanism.

### Q9. Does PAC inspect HTTPS content?

No. PAC determines proxy routing. HTTPS inspection is handled by the applicable proxy infrastructure and security configuration.

### Q10. Can PAC rules be used for specific applications?

Yes, provided the application uses the PAC configuration and exposes requests through a compatible proxy-selection mechanism.

### Q11. What happens when a PAC rule does not match?

The function continues evaluating subsequent statements. If no rule returns a value, the function may return undefined, which is not a reliable routing configuration.

Always define an intentional default return directive.

### Q12. Does the first matching condition always win?

The first condition that executes a `return` statement determines the result of that function invocation.

### Q13. Is `Country` a predefined PAC variable?

No. It must be defined by the particular implementation.

### Q14. Does PAC automatically cover all endpoint traffic?

No. PAC applies to clients and applications that support and use the configured PAC mechanism. It is not a universal endpoint traffic interception mechanism.

---

# 21. Glossary

| Term | Definition |
|---|---|
| PAC | Proxy Auto-Configuration |
| ZIA | Zscaler Internet Access |
| ZCC | Zscaler Client Connector |
| Proxy | An intermediary handling client requests |
| DIRECT | Connect without the PAC-selected proxy |
| Explicit Proxy | A proxy explicitly configured by the client |
| Traffic Steering | Selecting the appropriate traffic-forwarding path |
| Bypass | Excluding traffic from a particular proxy path |
| Wildcard | Pattern character used for matching strings |
| DNS | Domain Name System |
| FQDN | Fully Qualified Domain Name |
| GRE | Generic Routing Encapsulation |
| IPSec | Internet Protocol Security |
| Z-Tunnel | Zscaler tunnel-based forwarding mechanism |
| SSL Inspection | Inspection of applicable encrypted traffic |
| URL Filtering | Policy-based control of website access |
| Cloud App Control | Application-aware security policy enforcement |
| Fallback | An alternative route used when the primary route is unavailable |

---

# 22. References and Further Reading

The following resources provide additional technical information:

1. [Zscaler Documentation](https://help.zscaler.com/)
2. [Zscaler Internet Access Documentation](https://help.zscaler.com/zia)
3. [MDN: Proxy Auto-Configuration (PAC) File](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Proxy_servers_and_tunneling/Proxy_Auto-Configuration_PAC_file)
4. [Microsoft: Windows Proxy Settings](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-winhttp)
5. [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)

---

# Final Takeaway

PAC files are an important component of enterprise proxy architecture, providing flexible, programmable control over how compatible clients select their traffic-forwarding paths.

In a Zscaler environment, understanding PAC logic is particularly useful when investigating proxy selection, unexpected DIRECT connections, domain bypasses, traffic visibility and forwarding-related issues.

A properly designed PAC file should be:

- Predictable in its routing decisions.
- Clear in its conditional logic.
- Documented and maintainable.
- Tested against both matching and non-matching destinations.
- Aligned with the organisation's security and traffic-forwarding architecture.

**Understand the condition. Understand the return directive. Understand where the traffic goes.**

That is the foundation of effective PAC file engineering.

---
