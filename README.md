# Week 1 — Day 3: Practical Labs & Metasploitable Setup

> **Session Structure:** Part 1 — Metasploitable Setup (20 min) | Part 2 — Practical Labs (70 min) | Part 3 — Quiz 1 (10 min)



## Today's Agenda

| Part | Topic | Duration |
|------|-------|----------|
| **Part 1** | Finish Metasploitable Setup & Network Verification | 20 minutes |
| **Part 2** | Practical Labs (Phishing, Passwords, Social Engineering) | 70 minutes |
| **Part 3** | Quiz 1 — Week 1 Content Review | 10 minutes |



## Part 1: Metasploitable 2 — Complete Setup Guide

### What Is Metasploitable 2?

Metasploitable 2 is an intentionally vulnerable Linux virtual machine designed for penetration testing practice. It hosts a range of deliberately insecure services and web applications that you attack from your Kali Linux machine — all inside an isolated, safe lab environment.



### Step 1 — Download

- **Source:** [https://sourceforge.net/projects/metasploitable/](https://sourceforge.net/projects/metasploitable/)
- Click **Download** — the file is approximately **800MB** as a `.zip` archive
- Extract the archive — you will receive a folder containing a **`.vmdk`** (Virtual Machine Disk) file

> The `.vmdk` is the actual hard disk of the Metasploitable 2 machine. You do not install an OS — you simply point VirtualBox to this file.



### Step 2 — Create the Virtual Machine in VirtualBox

#### 2a. New VM Configuration

| Setting | Value |
|---------|-------|
| **Name** | Metasploitable2 |
| **Type** | Linux |
| **Version** | Ubuntu (64-bit) |
| **RAM** | 512 MB – 1024 MB |

Steps:
1. Open **VirtualBox** → click **New** (blue star icon)
2. Enter the name and type settings above → click **Next**
3. Set RAM allocation → click **Next**

#### 2b. Hard Disk — Critical Step

1. Select **"Use an existing virtual hard disk file"**
2. Click the **folder icon** to browse
3. Navigate to your extracted Metasploitable folder
4. Select the **`.vmdk`** file → click **Choose** → click **Create**

> **Do not create a new virtual disk.** The `.vmdk` already contains the full OS and all vulnerable services.



### Step 3 — Network Configuration (Security Critical)

This is the most important configuration step. Metasploitable 2 is intentionally vulnerable — it must **never** be connected to the internet or a shared network.

1. Select your new Metasploitable VM in VirtualBox
2. Click **Settings → Network**
3. Change **"Attached to:"** from `NAT` → **`Host-only Adapter`**
4. Click **OK**

> Both Kali Linux and Metasploitable 2 must be on the **same Host-Only adapter** so they can communicate with each other while remaining completely isolated from external networks.

**Path:** `Settings → Network → Adapter 1 → Host-Only Adapter`



### Step 4 — Start and Log In

1. Select the VM → click the green **Start** arrow
2. Wait for the boot sequence to complete
3. Log in with the default credentials:

```
Username: msfadmin
Password: msfadmin
```



### Step 5 — Verify Network Connectivity

Once both VMs are running, confirm they can communicate:

**On Metasploitable 2 — get its IP address:**
```bash
ifconfig
```
Note the IP address (typically in the `192.168.56.x` range on Host-Only).

**On Kali Linux — test connectivity:**
```bash
ping [metasploitable-ip]
```

If you see replies, your lab environment is fully operational.



### How to Interact with Metasploitable 2

Once the VM is running and you have its IP, you access it two ways:

#### Via Web Browser (Vulnerable Web Apps)
From your Kali Linux browser, navigate to:
```
http://[metasploitable-ip]
```
You will see a menu of intentionally vulnerable web applications including:
- **DVWA** (Damn Vulnerable Web Application)
- **Mutillidae**
- **WebDAV**, **TWiki**, and others

#### Via Attack Tools (From Kali Linux)

| Tool | Purpose |
|------|---------|
| **Nmap** | Port scanning and service enumeration |
| **Metasploit** | Exploitation framework |
| **Burp Suite** | Web application security testing |


### Lab Environment Pre-Flight Checklist

Before beginning any lab exercise, confirm:

- [ ] VirtualBox installed and running
- [ ] Kali Linux VM booted and logged in
- [ ] Metasploitable 2 VM created and running
- [ ] Both VMs set to **Host-Only** network adapter
- [ ] Kali can successfully `ping` Metasploitable 2

> If any item is not checked, resolve it before proceeding. You can follow the labs theoretically and fix the environment at home.



## Part 2: Practical Labs


## Lab 1: Phishing Email Identification

**Duration:** 25 minutes  
**Objective:** Learn to identify phishing emails, recognize red flags, and practice safe email habits.

### Why This Matters

- **90% of all cyber attacks begin with a phishing email**
- A single click can compromise an entire organization's network
- Phishing is the most common attack vector you will encounter in any security role



### Phishing Attack Types

| Type | Description |
|------|-------------|
| **Phishing** | Mass email campaign targeting large numbers of people |
| **Spear Phishing** | Targeted attack using personalized, researched information |
| **Smishing** | Phishing delivered via SMS text message |
| **Vishing** | Phishing conducted over a voice phone call |
| **BEC** | Business Email Compromise — impersonating executives to authorize fraudulent transactions |



### Case Study 1: Fake Bank Email

**Email Details:**

```
From:    security@paypa1-support.com
Subject: URGENT! Your Account Will Be Suspended
Body:    Dear Valued Customer, We detected suspicious activity...
         Click here within 24 hours to verify your account.
```

**Red Flags Analysis:**

| Red Flag | Why It's Suspicious |
|----------|---------------------|
| **Spoofed domain:** `paypa1-support.com` | Uses the digit `1` in place of the letter `l` — classic typosquatting. Real PayPal emails come from `@paypal.com` |
| **Urgent subject line** | "Account will be suspended" is designed to trigger panic and bypass rational thinking |
| **Generic greeting:** "Dear Valued Customer" | Legitimate financial institutions address you by your full name |
| **Suspicious link destination** | Hovering over the link reveals it points to `paypal-verify-2024.ru` — a Russian domain |
| **Grammar inconsistencies** | Professional organizations thoroughly proofread all outgoing communications |

**Verdict:** `100% PHISHING — DELETE IMMEDIATELY`



### Case Study 2: Prize Winner Scam (SMS / Smishing)

**SMS Message:**

```
Congratulations! You've won KES 500,000 from Safaricom promotion.
Click here to claim: bit.ly/win500k
Reply with your M-Pesa PIN to verify.
```

> This type of scam is extremely common in Kenya and targets M-Pesa users specifically.

**Red Flags Analysis:**

| Red Flag | Why It's Suspicious |
|----------|---------------------|
| **Unsolicited prize** | You never entered a competition — if it sounds too good to be true, it is |
| **Shortened URL** | `bit.ly` links conceal the actual destination — you cannot see where you are being sent |
| **Requesting M-Pesa PIN** | **This is the biggest red flag.** No legitimate company — including Safaricom — will EVER ask for your PIN or password |
| **Urgency to claim** | "Claim now" pressure tactics bypass careful thinking |
| **Delivered via SMS** | Major promotions are announced through official channels, not random text messages |

**Verdict:** `SMISHING (SMS Phishing) — IGNORE & DELETE`



### Case Study 3: CEO Email Fraud (Spear Phishing / BEC)

**Email Details:**

```
From:    ceo@yourcompany.com  ← appears legitimate
Subject: URGENT - Wire Transfer Needed
Body:    Hi Sarah, I'm in a meeting and need you to transfer $50,000
         to this supplier immediately. Account details attached.
         Keep this confidential.
         - [CEO Name]
```

**Why This Is Convincing:**
- Uses real employee names (CEO and target)
- Professional language with no grammar errors
- Appears to come from the CEO's actual email domain
- Carries an air of authority and legitimacy

**Subtle Red Flags:**

| Red Flag | Detail |
|----------|--------|
| **Spoofed email header** | The actual email header `Return-Path` field will reveal a different sending address |
| **Bypassing approval processes** | CEOs do not typically authorize wire transfers via email alone |
| **Unusual secrecy** | Requesting confidentiality is a manipulation tactic to prevent verification |
| **Extreme urgency** | Designed to make the target act before thinking |

**What the target should do:**
- Do **NOT** execute the transfer based on the email alone
- Call the CEO directly using a **known phone number** — not any number provided in the email
- Follow standard company financial authorization procedures regardless of who appears to be asking

> This attack class is known as **Business Email Compromise (BEC)**. BEC attacks cost organizations billions of dollars annually and are among the most financially damaging forms of cybercrime.

**Verdict:** `SPEAR PHISHING / BEC — VERIFY VIA SEPARATE CHANNEL IMMEDIATELY`



### Email Verification Techniques

#### 1. Check the Sender Address
- Look for subtle character substitutions: `micros0ft.com`, `goog1e.com`, `paypa1.com`
- Hover over the displayed sender name to reveal the actual underlying email address
- Verify the domain matches the organization exactly

#### 2. Examine Links Before Clicking
- Hover your mouse over any hyperlink — **do not click**
- Verify the URL shown in the status bar matches the claimed sender's domain
- Confirm the link uses **HTTPS** and has the correct TLD (`.com`, `.org`, etc., not `.ru`, `.tk`, etc.)

#### 3. Inspect Email Headers
- In Gmail: **View → Message Source** (or press Ctrl+U)
- Key fields to examine:
  - `Return-Path:` — where replies actually go
  - `Received:` — the actual mail server path
  - `X-Originating-IP:` — the originating IP address

#### 4. When In Doubt
- Contact the sender through an **official, independently verified channel**
- Call using a number sourced from the organization's **official website**
- Never use any contact information contained within the suspicious message itself



### Master Phishing Red Flags Checklist

| Flag | Description |
|------|-------------|
| `[X]` **Misspelled domain** | Typosquatting using numbers or alternate characters |
| `[X]` **Generic greeting** | "Dear Customer" instead of your actual name |
| `[X]` **Urgent/threatening language** | Account suspended, act within 24 hours |
| `[X]` **Password or PIN request** | No legitimate organization ever asks for this |
| `[X]` **Too-good-to-be-true offer** | Prize winnings, lottery wins, unclaimed funds |
| `[X]` **Poor grammar or spelling** | Inconsistent with professional communications |
| `[X]` **Suspicious or shortened links** | Hidden destination, mismatched domain |
| `[X]` **Unsolicited attachment** | Unexpected files, especially `.exe`, `.zip`, `.doc` with macros |
| `[X]` **Request for secrecy** | "Don't tell anyone about this" |

### Immediate Response Protocol

When you receive a phishing message:
1. **Do not click** any links or open any attachments
2. **Report** it to your IT/security team or email provider
3. **Delete** the message from your inbox
4. **Warn** colleagues if it appears to be a widespread campaign



## Lab 2: Password Strength Testing

**Duration:** 20 minutes  
**Objective:** Check whether your passwords have been compromised in known data breaches, understand what constitutes a strong password, and establish proper password hygiene.



### How Passwords Get Leaked

When attackers compromise a company's database, they extract credential files containing usernames and hashed (or sometimes plaintext) passwords. These files are then sold on darknet markets or published publicly — permanently exposing those credentials.

**Notable Real-World Breaches:**

| Breach | Year | Accounts Exposed |
|--------|------|-----------------|
| Yahoo | 2013 | 3 billion accounts |
| LinkedIn | 2012 | 117 million passwords |
| Facebook | 2019 | 533 million users |
| Adobe | 2013 | 153 million users |

**The Core Problem — Password Reuse:**
- Most people reuse the same password across multiple platforms
- If your LinkedIn password is the same as your email or bank password, a single breach compromises all of them
- One leaked credential can cascade into total account takeover across every service you use



### Tool: Have I Been Pwned (HIBP)

**URL:** [https://haveibeenpwned.com](https://haveibeenpwned.com)  
**Creator:** Security researcher Troy Hunt  
**Purpose:** Aggregates billions of credentials from known data breaches and allows users to safely check exposure

#### Checking Your Email Address

1. Navigate to `https://haveibeenpwned.com`
2. Enter your email address in the search field
3. Click **"pwned?"**

**Interpreting Results:**

| Result | Meaning | Action Required |
|--------|---------|-----------------|
| **Green** | No breaches found for this email | Continue with good practices |
| **Red** | Email found in one or more data breaches | Change passwords on affected sites immediately |

The results display which specific services were breached and when, allowing you to identify exactly which passwords need to be changed.

> HIBP is completely safe. Troy Hunt is a Microsoft Regional Director and globally recognized security researcher. Your email is not stored or misused.



### Checking Individual Passwords

**URL:** [https://haveibeenpwned.com/Passwords](https://haveibeenpwned.com/Passwords)

#### How It Works — k-Anonymity Model

HIBP uses a cryptographic technique called **k-anonymity** to protect your privacy:
1. Your password is hashed locally using SHA-1
2. Only the **first 5 characters** of the hash are sent to the API
3. The API returns all matching hash suffixes
4. Your device checks the full hash locally — your actual password is never transmitted

#### Common Passwords and Their Exposure Count

| Password | Times Found in Breaches |
|----------|------------------------|
| `password123` | 7,830,000+ times |
| `qwerty` | 3,912,000+ times |
| `iloveyou` | 1,635,000+ times |
| `admin` | 3,400,000+ times |

> **Important:** Do NOT test your current active passwords on any online tool. Test old passwords, example passwords, or passwords you are considering but have not yet used.



### Password Construction: Bad vs. Good

#### Characteristics of a WEAK Password

| Weakness | Example |
|----------|---------|
| Too short (under 12 characters) | `pass1234` |
| Dictionary words | `password`, `admin`, `welcome` |
| Personal information | Your name, birthday, phone number |
| Sequential patterns | `qwerty`, `123456`, `abcdef` |
| Common character substitutions | `P@ssw0rd` — attackers know these patterns |

#### Characteristics of a STRONG Password

| Requirement | Detail |
|-------------|--------|
| **12+ characters** | Longer is exponentially harder to crack |
| **Mixed character types** | Uppercase, lowercase, numbers, and symbols |
| **Unpredictable** | No recognizable words, patterns, or personal data |
| **Unique per account** | Never reuse a password across multiple services |
| **Passphrase approach** | Combine unrelated words with symbols: `Coffee!Morning@2024#Kenya` |

> A passphrase like `Coffee!Morning@2024#Kenya` is 26 characters, highly memorable, and contains all character classes — making it exponentially more resistant to brute force than a short complex password.



### Password Managers

A password manager is currently the single most impactful security practice you can adopt. It eliminates the need to memorize passwords, removes the temptation to reuse them, and generates cryptographically strong unique passwords for every account.

**How it works:** You remember one strong master password. The manager handles everything else — securely generating, storing, and auto-filling credentials for every site.

**Recommended Password Managers:**

| Tool | Cost | Notes |
|------|------|-------|
| **Bitwarden** | Free (open-source) | Best free option — fully featured, cloud sync, open-source auditable code |
| **KeePass** | Free (offline) | Local-only storage, manual sync, maximum privacy |
| **LastPass** | Free tier available | Popular, user-friendly, browser integration |
| **1Password** | Paid | Excellent UX, strong security model, travel mode feature |

> **Action item:** Set up Bitwarden this week. It is free, open-source, cross-platform, and represents the single highest-impact security improvement available to you right now.



## Lab 3: Social Engineering Simulation

**Duration:** 25 minutes  
**Objective:** Experience social engineering tactics firsthand, understand the psychological principles attackers exploit, and practice real-world defense responses.



### What Is Social Engineering?

Social engineering is the art of manipulating people into divulging confidential information or performing actions that compromise security. Unlike technical attacks, social engineering exploits human psychology rather than system vulnerabilities.

> **Key insight:** The most advanced technical security systems can be bypassed entirely if an attacker can simply convince a human to hand over access.



### Core Psychological Principles Attackers Exploit

| Principle | How It's Weaponized |
|-----------|---------------------|
| **Authority** | Impersonating IT, management, or law enforcement to issue commands |
| **Urgency** | "Act immediately or your account will be closed" — removes time for rational thinking |
| **Fear** | Threatening consequences to trigger stress-based compliance |
| **Reciprocity** | Doing a small favor first to create a sense of obligation |
| **Social proof** | "Everyone else in the office already did this" |
| **Liking/Sympathy** | Being friendly, relatable, or appearing to be in a difficult situation |



### Scenario 1: The IT Support Call (Vishing)

**Setup:**
- Attacker calls the target's office phone, impersonating IT support
- Target is a regular employee at their workstation

**Attacker Script:**
```
"Hi, this is John from IT. We're upgrading security systems today
and need to verify your credentials. Can you confirm your username
and password so I can update your account?"
```

**Tactics Used:**

| Tactic | Description |
|--------|-------------|
| **Authority** | Claims to be from IT — a position of technical authority |
| **Legitimacy** | Uses internal-sounding jargon ("upgrading security systems") |
| **Urgency** | Implies the upgrade is happening now and requires immediate action |
| **Direct credential request** | Simply asks outright — surprisingly effective |

**Red Flags:**
- IT departments never ask for passwords over the phone — ever
- The call was unsolicited with no prior notification
- No method offered to verify the caller's identity

**Correct Response:**
```
"I'll need to call the IT helpdesk directly to verify this request before
I can share any account information."
```
Then: hang up, find the official IT helpdesk number through internal directories or the company website, and call them independently.

> **Core rule:** Never provide credentials to anyone who contacts you. If IT needs access to your account, they have administrative tools that do not require your password.



### Scenario 2: The Forgotten Badge (Physical Tailgating)

**Setup:**
- Attacker attempts to gain unauthorized entry to a secured building
- Target is a legitimate employee approaching a badge-access door

**Attacker Approach:**
```
Stands near door with arms full of coffee cups and boxes, appearing
stressed and in a hurry.

"Oh no, I forgot my badge! Can you hold the door? I'm running late
for the meeting on the 3rd floor."
Dressed professionally. Friendly smile. Appears completely legitimate.
```

**Why This Works:**

| Psychological Trigger | Explanation |
|----------------------|-------------|
| **Sympathy creation** | Arms full, running late — creates a situation where refusing feels unkind |
| **Social conditioning** | People are conditioned to hold doors and help colleagues |
| **Visual legitimacy** | Professional attire signals belonging |
| **Urgency** | Running late narrative discourages the target from taking time to question |

**Red Flags:**
- You do not recognize this individual
- They have no badge and no alternative verification
- The situation feels engineered to make refusal feel rude

**Correct Response:**
```
"Sorry, company policy requires everyone to use their own badge.
I can call security to come and help you, or reception can issue
you a temporary visitor pass."
```

> **Core rule:** Security over politeness. Real employees who genuinely forgot their badge will understand and appreciate proper security procedures. Only attackers will push back aggressively against policy enforcement.



### Social Engineering Defense Framework

#### 1. Verify, Verify, Verify
- Always confirm identity through an **independent, official channel**
- Call back using a number you sourced yourself — never use contact details provided by the suspicious party
- Ask verification questions that only a legitimate insider would know

#### 2. Follow Security Policies Unconditionally
- Policies exist because past attacks exploited the exact gaps they address
- "But they seemed really urgent / upset / authoritative" is not a valid exception
- Consistent policy adherence is your strongest defense

#### 3. Trust Your Instincts
- If an interaction feels manipulative, coercive, or simply off — it probably is
- You are always permitted to say **no** and to request verification
- Slow down — urgency is a weapon attackers use to prevent careful thinking

#### 4. Recognize the Four Primary Manipulation Levers

```
URGENCY      → "You must act NOW or something bad will happen"
AUTHORITY    → "I'm your boss / IT / the police"
FEAR         → "Your account will be deleted / you'll be fired"
RECIPROCITY  → "I did something for you — now help me"
```

When you feel any of these being applied to you, **stop and verify before acting**.

#### 5. Report Everything
- Any suspicious call, email, or in-person interaction should be reported to IT or the security team immediately
- Your report may protect colleagues who receive the same attack



## Session Summary — Key Takeaways

### Lab 1: Phishing Identification
- 90% of cyber attacks begin with phishing
- Always verify sender domains character by character
- Hover over links before clicking — check the actual destination
- When in doubt, contact the sender through an independent, verified channel

### Lab 2: Password Security
- Check your email at [haveibeenpwned.com](https://haveibeenpwned.com)
- Use passwords that are 12+ characters, unique per site, and never composed of dictionary words or personal information
- Install and use **Bitwarden** — it is free, open-source, and eliminates the password reuse problem entirely

### Lab 3: Social Engineering Defense
- Social engineering exploits human psychology, not technical vulnerabilities
- The four manipulation levers are: urgency, authority, fear, and reciprocity
- Always verify identity through official channels before acting on any unusual request
- Security over politeness — enforce policies consistently, without exception



## Post-Session Action Items

- [ ] Check your primary email address on [haveibeenpwned.com](https://haveibeenpwned.com)
- [ ] If any breaches are found — change those passwords immediately
- [ ] Set up **Bitwarden** and begin migrating passwords
- [ ] Confirm your Metasploitable 2 VM boots and you can reach its IP from Kali
- [ ] Verify inter-VM connectivity: `ping [metasploitable-ip]` from Kali terminal
- [ ] Take a snapshot of both VMs at their current clean state
- [ ] Review Week 1 terminology in preparation for Quiz 1



## Quick Reference: Phishing vs. Legitimate Communication

| Factor | Phishing | Legitimate |
|--------|----------|------------|
| **Greeting** | Generic ("Dear Customer") | Personalized (your full name) |
| **Sender domain** | Misspelled or unrelated | Exact official domain |
| **Link destination** | Hidden, mismatched, or foreign TLD | Matches the claimed sender |
| **Tone** | Urgent, threatening, fearful | Professional and measured |
| **Credential request** | Asks for password/PIN | Never requests credentials |
| **Grammar** | Inconsistent, errors present | Professionally proofread |
| **Contact info** | Included in the suspicious message | Found on official website independently |



> **Legal Reminder:** All lab exercises are conducted exclusively within the isolated virtual environment. Applying any of these techniques against systems you do not own or have explicit written authorization to test is illegal and strictly prohibited.
