# Common network security threats

**Oasis Infobyte · Security Analyst Internship · Task 4**  
Prashant Mishra

## Introduction

Consider a student opening a university portal on results day. The portal may be unreachable, the connection may be intercepted, or the correct web address may lead to the wrong server. Each failure calls for a different response. This report examines four threats through documented incidents and identifies controls that network administrators can apply at the relevant point in the network.

## 1. Denial of service (DoS) and distributed denial of service (DDoS)

**How it works.** A denial-of-service attack consumes a resource that legitimate users need, such as bandwidth, connection slots or application processing time. A distributed attack draws traffic from many systems. Blocking a single address may have little effect when the traffic arrives from thousands of sources.

**Incident and impact.** On 28 February 2018, GitHub went offline for five minutes and experienced intermittent disruption for another four. The attack used memcached servers to amplify traffic. Developers temporarily lost reliable access to hosted work. Even a short outage can delay automated builds that need to fetch code. [1]

### Three mitigations

1. Arrange traffic filtering with an upstream provider before an incident. When the internet link is full, a local firewall receives the traffic too late to free that capacity.
2. Apply rate limits to expensive application requests. Test them against normal peaks so that users sharing a campus connection can still sign in.
3. Distribute traffic across multiple sites using a provider with an anycast network. Monitor capacity at each site and rehearse the response to a traffic surge. [1, 2]

## 2. Man-in-the-middle (MITM) attacks

**How it works.** An intermediary secretly relays communication between two parties. If the client accepts a false server identity, the intermediary may be able to read or change information while both parties believe they are communicating directly.

**Incident and impact.** In August 2011, Google reported attempted interception of connections to its services, primarily affecting users in Iran. A fraudulent certificate issued by DigiNotar could make an impostor appear trustworthy to some browsers. Google described how Chrome detected the certificate problem. Successful interception could expose private messages or session information. The report of an attempt alone does not establish that every targeted account was compromised. [3]

### Three mitigations

1. Serve the entire application over HTTPS and enable HTTP Strict Transport Security (HSTS) after testing. This helps browsers enforce encrypted connections on subsequent visits. [4]
2. Require applications to check the certificate chain and hostname. Train users to stop and report certificate warnings.
3. Keep browsers and operating system trust stores updated so they receive decisions to distrust compromised certificate authorities. HSTS alone cannot identify a fraudulent certificate that the browser still trusts. [3, 4]

## 3. IP spoofing

**How it works.** IP spoofing means placing a false source address on a network packet. Replies normally travel to the claimed address. This makes spoofing especially relevant to reflection attacks, where other servers send unwanted replies to a victim.

**Incident and impact.** In March 2013, the attack against Spamhaus involved open DNS resolvers. Requests appeared to originate from the victim, so resolvers sent their replies toward the victim. The volume of replies strained network capacity and threatened service availability. The servers sending those replies were not necessarily the original source of the attack. [5, 6]

### Three mitigations

1. At customer-facing network boundaries, follow BCP 38 and accept only packets with source addresses the customer is entitled to use. [6]
2. At the organisation’s internet edge, reject traffic arriving from outside that claims a source address reserved for the internal network. Account for legitimate tunnels when defining rules.
3. Restrict recursive DNS service to authorised clients. This reduces the chance of the organisation’s own resolver being used to reflect traffic toward others. [7]

## 4. DNS poisoning and spoofing

**How it works.** The Domain Name System (DNS) helps a device find the server for a name. A spoofed DNS reply supplies false information. If a resolver stores the false record in its cache, it may give the same incorrect answer to many users until that entry expires or is removed.

**Incident and impact.** In 2011, Kaspersky researchers described DNS cache poisoning at several Brazilian internet providers. Users trying to reach familiar services encountered redirects that encouraged malware installation. A single incorrect cached answer can affect many people who share a resolver, even when they type the right address. [8]

### Three mitigations

1. Enable DNS Security Extensions (DNSSEC) validation on recursive resolvers. For properly signed domains, the resolver can reject answers that fail authentication.
2. Keep resolver software patched and retain randomised source ports and transaction identifiers. These make forged replies harder to match to outstanding requests.
3. Limit access to DNS administration, log record changes and investigate unexpected answers by checking them against authoritative records. After correcting the cause, clear affected cached entries and verify the results. [7]

## Comparison

The ratings below are qualitative estimates for a typical small organisation. Difficulty depends on access, scale and existing controls. Ease of mitigation refers to the defender’s ability to reduce risk.

| Threat | Attack vector | Who is at risk | Difficulty to execute | Ease of mitigation |
|---|---|---|---|---|
| DoS / DDoS | Excess requests or reflected traffic | Public portals, APIs and hosting providers | Variable, higher for sustained large floods | Low when the internet link is saturated |
| MITM | Interception combined with a failure to verify identity | Users of poorly protected connections | High against correctly configured HTTPS | Moderate with managed clients and HTTPS |
| IP spoofing | Forged packet source address | Reflection victims and operators of exposed services | Lower on networks without source filtering | High at a controlled source network, low for a remote victim |
| DNS poisoning | False records accepted by a resolver | Everyone sharing the affected resolver | High against a patched, validating resolver for signed domains | Moderate because protection also depends on domain signing |

## Conclusion — three takeaways for a network administrator

1. **Identify the failing resource.** Compare bandwidth, application response times and DNS answers before selecting a response. A busy portal on results day can also be a legitimate traffic spike.
2. **Place controls where they work.** Source filtering belongs close to the sender, flood protection may require an upstream provider, and server identity checks belong on the client.
3. **Verify recovery from a user’s perspective.** Confirm that a trusted device resolves the expected address, accepts the correct certificate and can complete a normal request. Record the outcome and update the response plan.

## References

1. GitHub (2018). [February 28th DDoS Incident Report](https://github.blog/news-insights/company-news/ddos-incident-report/).
2. Cloudflare. [Frequently asked questions for DDoS Protection](https://developers.cloudflare.com/ddos-protection/frequently-asked-questions/).
3. Google Security Blog (2011). [An update on attempted man-in-the-middle attacks](https://security.googleblog.com/2011/08/update-on-attempted-man-in-middle.html).
4. OWASP. [HTTP Strict Transport Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Strict_Transport_Security_Cheat_Sheet.html).
5. Cloudflare (2013). [The DDoS that almost broke the Internet](https://blog.cloudflare.com/the-ddos-that-almost-broke-the-internet/).
6. RFC Editor. [BCP 38 · RFC 2827 — Network Ingress Filtering](https://www.rfc-editor.org/info/bcp38/).
7. NIST. [SP 800-81 Rev. 3 · Secure Domain Name System (DNS) Deployment Guide](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-81r3.pdf).
8. Fabio Assolini, Securelist (2011). [Massive DNS poisoning attacks in Brazil](https://securelist.com/massive-dns-poisoning-attacks-in-brazil/31628/).
