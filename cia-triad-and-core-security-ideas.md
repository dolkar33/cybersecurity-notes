# The CIA Triad and Core Security Ideas

This is the first part of my cybersecurity fundamentals notes. It covers the CIA triad, the difference between a vulnerability, threat, attack and risk, and the main ways to protect things (two-factor, least privilege and defense in depth). 

## Assets and attackers

The things we protect are called **assets**. Examples are my accounts (Discord, email), my files and passwords, a company's customer data, and servers.

The person trying to get in is called an **attacker**. They can want money, data, to knock a website offline, or sometimes just a better grade. Many attackers aren't geniuses. They use automatic tools and try thousands of targets, hoping a few are careless.

## Four words that look the same but aren't

I'll use my house as the example.

- **Vulnerability:** a weakness. A door that doesn't lock. On a computer, it's something like a weak password or an account with no two-factor.
- **Threat:** someone or something that could use that weakness. The burglar walking down the street.
- **Attack:** when the threat actually occurs. The burglar tries the door.
- **Risk:** how likely it is that harm happens, and how bad it would be. A broken lock on a busy street is high risk. A broken lock on an empty shed is low risk.

## The CIA triad

## The CIA triad

The CIA triad is the set of three main goals in security: **Confidentiality**, **Integrity** and **Availability**. The name comes from their first letters. Every security measure supports at least one of the three.

**Confidentiality** means only the right people can see the information. It protects things like passwords, private messages and bank details. It's broken when someone reads what they shouldn't. Passwords, two-factor, encryption (the HTTPS lock) and file permissions help protect it.

**Integrity** means the information is correct and nobody changed it without permission. It's broken when someone edits data they aren't allowed to edit. File permissions (the write switch), logs that record who changed what, and TLS help protect it.

**Availability** means the system works when people need it. It's broken by things like a DDoS attack that keeps real users out. Backups and DDoS protection help protect it.

A way I remember them: a diary with a lock is confidentiality, a sealed exam paper is integrity, and a shop that's open when you arrive is availability.

## My Discord account takeover

Someone logged into my Discord account while I was asleep and sent a fake "you won" message to my friends and servers. My account had no two-factor, which made it easy.

Looking at it with the CIA triad:
- **Confidentiality** was broken, because someone else got into my private account.
- **Integrity** was broken, because messages went out that I didn't write but that looked like mine.
- **Availability** was barely affected. When I woke up, Discord had only stopped me from messaging new people. My old chats still worked.

I think that was a smart way to respond. The scam spread by reaching new people, so blocking that slowed it down, while I could still use my account normally.

And with the four words:
- **Vulnerability:** no two-factor
- **Threat:** the scammer
- **Attack:** the takeover itself

## Example: someone changes exam results

Say a hacker breaks into a school's website and changes the exam results that students see. Nothing is stolen and the site stays online.

The goal that was hurt is **integrity**, because the information was changed by someone who wasn't allowed to. The students didn't get the results they earned, and the school's reputation suffers too. That real-world damage is called the **impact**.

How might it have happened?
- **A weak password.** Many schools use something easy like the school name plus a number. Guessing passwords until one works is a brute-force attack.
- **No two-factor.** With two-factor, a guessed password alone wouldn't be enough.
- **An insider.** The attacker could be a student at the same school who wanted a better grade. Insiders already know how the system works, which makes them dangerous.

## Authentication vs authorization

I mixed these two up at first, so I wrote the difference down.

- **Authentication** is proving who you are, like logging in.
- **Authorization** is what you're allowed to do after you're in, like your permissions.

## Two-factor authentication (2FA)

2FA asks for two different kinds of proof. Two passwords wouldn't count, because they're the same kind. The usual kinds are:
- something I know (a password)
- something I have (my phone, which gets a code)
- something I am (a fingerprint)

If someone guesses my password, they still need my phone. It's not perfect, because someone can be tricked into giving away the code, but it makes attacks much harder.

## Least privilege

Least privilege means everyone only gets the access they need to do their job, and nothing more. In the school example, a student account should never be able to change grades, and only two or three trusted accounts should be able to edit results.

Fewer accounts with power means fewer ways for an attacker to get in. And if one account is broken into, the damage stays small. It's the same idea as the file permissions I practiced, where the write switch decides who can change something.

## Defense in depth

No single defense is enough, so security uses several together. For the school, that would be:
- strong, unique passwords
- two-factor on accounts that can change data
- least privilege, so only a few people can edit results
- logs and alerts, so every grade change records who did it and when
- backups, so wrong data can be restored

Two-factor and least privilege work well together. Least privilege makes fewer accounts matter, and two-factor protects those accounts.
