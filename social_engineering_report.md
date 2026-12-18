# Social engineering attacks

**Oasis Infobyte · Security Analyst Internship · Task 5**  
Prashant Mishra

## Introduction

Social engineering is the use of deception to persuade someone to reveal information, grant access or take an unsafe action. It works because the request often fits an ordinary routine. An employee waiting for technical support may welcome a call about a connection problem. A student who finds a USB drive may simply want to return it. In both situations, the person has a good reason to act quickly and little reason to question the request. The safest response is easier when the organisation provides a trusted way to verify requests and report concerns. [1, 5, 6]

## 1. Phishing

Phishing uses a deceptive message or call to prompt an action, such as signing in through a misleading link. A familiar logo may make the page look convincing even when the browser is displaying an unfamiliar domain. [1, 3]

| Type | What distinguishes it | Example warning sign |
|---|---|---|
| Spear phishing | Targets a specific person or group | A message names your project but asks you to use an unfamiliar file-sharing site |
| Whaling | Targets a senior decision-maker | An unexpected legal notice asks a director to sign in immediately |
| Vishing | Uses a voice call | A caller asks you to read out a verification code |
| Smishing | Uses an SMS or text message | A text warns of account suspension and links to a sign-in page |

These categories can overlap. A personalised text sent to a company director can be both whaling and smishing.

### Case study · Cloudflare, July 2022

At least 76 Cloudflare employees received texts in under a minute. The link appeared to lead to the company's sign-in service. Some employees entered credentials, but the company reported that its physical security keys prevented the attackers from signing in. The keys checked which site was requesting authentication. A convincing copy of the sign-in page could not satisfy that check. [2, 4]

### Four prevention measures

1. Open the service through a saved bookmark or official app when an unexpected message asks you to sign in.
2. Verify urgent requests using a number from a trusted directory, even when the message includes a callback number.
3. Enable phishing-resistant multi-factor authentication, such as a FIDO security key, especially for work accounts.
4. Report suspicious messages promptly. If you entered a password, tell the security team immediately and change it through the official service. [2–4]

## 2. Pretexting

Pretexting uses a fabricated situation to make a request seem authorised. The person making the request assumes a plausible role, refers to a familiar problem and presents a sensitive action as a routine part of solving it. Knowing internal details can make the story believable, but it does not establish the caller's identity. [1, 5]

### Case study · Twitter, July 2020

According to the New York State Department of Financial Services, callers posing as Twitter IT staff contacted employees about virtual private network (VPN) problems. Employees working remotely had experienced genuine connection issues. The story therefore matched their experience. The incident ultimately compromised 130 Twitter accounts, and attackers used prominent accounts to promote a cryptocurrency scam. [5]

The call was **vishing** because it used voice communication. The invented support problem was the **pretext**. Recognising the distinction helps employees spot the same story if it arrives by email or chat.

### Three prevention measures

1. End an unsolicited support call and contact the help desk through the staff directory. Confirm that a matching support ticket exists.
2. Refuse requests for passwords or one-time codes and reject unexpected login approvals. Report repeated prompts to IT.
3. Limit administrative access to employees who need it. Require independent approval for sensitive actions such as changing account recovery details. [3, 5]

## 3. Baiting

Baiting offers something that makes a person want to interact with an object or file. **Physical bait** might be an unfamiliar USB drive left in a common area. **Digital bait** could be a supposed free software installer or a download advertised as exam notes. Opening the file may expose the device to unwanted software or lead the user to a fraudulent sign-in page. [1]

### Case study · University campus USB study

In a controlled field study, Tischer and colleagues placed 297 USB drives around a university campus. Someone connected the first drive within six minutes. Survey responses showed that some participants hoped to find the owner. The experiment measured risky behaviour. It did not establish that participants' computers were infected. [6]

The finding gives campus IT teams a practical lesson. A student who wants to return a drive needs a safe place to hand it in.

### Three prevention measures

1. Give unknown drives to IT or lost property without connecting them to a personal or university computer.
2. Install software through an approved catalogue or the publisher's official website. Avoid download prompts that ask you to disable security tools.
3. Restrict unapproved removable storage on managed devices and provide an IT review process for legitimate exceptions. [1, 6]

## 4. Quid pro quo

Quid pro quo means offering a benefit in exchange for an action. For example, someone might offer free technical assistance on condition that the recipient grants remote access. The warning sign is the requested exchange. In baiting, an attractive object or download can be enough to prompt interaction without a conversation. [1, 3]

**Prevention.** Decline unexpected offers that require account access. Start a new support request through the official portal and verify the technician's identity before approving any remote session. End the session and notify IT if the request exceeds the agreed work.

## Comparison

| Attack type | Primary target | Psychological lever | Best countermeasure |
|---|---|---|---|
| Phishing | People who use online accounts | Urgency or fear of losing access | Open the service independently and use phishing-resistant sign-in |
| Pretexting | Employees with access to information or systems | Trust in authority and familiar routines | Verify the request through a known channel |
| Baiting | People who find devices or download files | Curiosity, helpfulness or an attractive reward | Hand in unknown media and use approved downloads |
| Quid pro quo | People seeking help or a benefit | Reciprocity or relief | Verify the provider before granting access |

## Employee security awareness training checklist

- [ ] **Recognise the request.** Ask employees to identify the action requested in a sample text, email and phone call.
- [ ] **Practise a callback.** Have each employee find the genuine help desk number and verify a mock support ticket.
- [ ] **Protect sign-ins.** Demonstrate how to reject and report an unexpected authentication prompt.
- [ ] **Handle unknown media.** Show staff where to hand in a found USB drive and where to obtain approved software.
- [ ] **Rehearse reporting.** Have staff locate the reporting channel and practise explaining what happened, when it happened and whether they shared any information.

## Conclusion

The Cloudflare case shows how a security key can protect an account even after a person discloses a password. The Twitter incident shows why a believable support story deserves independent verification. The campus study explains why security training should give helpful people a safe way to act. Together, these examples support a simple workplace habit. Pause before granting access, verify through a trusted channel and report concerns early.

## References

1. IBM. [What is social engineering?](https://www.ibm.com/think/topics/social-engineering)
2. Cloudflare (2022). [The mechanics of a sophisticated phishing scam and how we stopped it](https://blog.cloudflare.com/2022-07-sms-phishing-attacks/)
3. US Federal Trade Commission. [How to avoid a scam](https://consumer.ftc.gov/articles/how-avoid-scam)
4. Cybersecurity and Infrastructure Security Agency. [Implementing phishing-resistant MFA](https://www.cisa.gov/sites/default/files/2023-01/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf)
5. New York State Department of Financial Services (2020). [Twitter investigation report](https://www.dfs.ny.gov/reports-and-publications/other-reports/Twitter_Report)
6. Tischer, M. et al. (2016). [Users really do plug in USB drives they find](https://www.cs.umd.edu/class/fall2023/cmsc614/papers/users-usb.pdf). IEEE Symposium on Security and Privacy.
