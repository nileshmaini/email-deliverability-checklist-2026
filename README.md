# Email Deliverability Checklist for 2026

Everything you need to get your emails into the inbox. Not spam. Not promotions. The inbox.

This checklist is maintained by the team at [EmailQo](https://emailqo.com), a cold email platform that routes through your own AWS SES.

## Before You Send a Single Email

- [ ] Buy a separate domain for cold outreach. Never use your primary domain.
- [ ] Redirect the outreach domain to your main website.
- [ ] Set up Google Workspace or Microsoft 365 on the outreach domain.
- [ ] Wait at least 2 weeks before sending any cold email from a new domain.

## DNS Authentication (Required in 2026)

Gmail rejects unauthenticated email since November 2025. Microsoft enforces since April 2026. These are not optional.

- [ ] **SPF record** on root domain. Include all sending services. Use `-all` not `~all`.
- [ ] **DKIM** configured and verified for every sending service.
- [ ] **DMARC** set to `p=quarantine` or `p=reject`. Not `p=none`.
- [ ] **MX records** pointing to your mail provider.
- [ ] **Custom tracking domain** if using a cold email platform. Shared tracking domains get flagged.

**Free check:** Run your domain through the [EmailQo Infrastructure Grader](https://emailqo.com/email-grader) to see your score out of 100.

## Email Warmup

- [ ] Start at 5 to 10 emails per day.
- [ ] Increase by 3 to 5 emails per day each week.
- [ ] Reach 30 to 50 emails per day per inbox after 3 to 4 weeks.
- [ ] Never skip warmup, even if you have used the domain before.
- [ ] Keep warmup running even after campaigns start.

## List Hygiene

- [ ] Verify every email address before adding it to a campaign.
- [ ] Remove any address that bounced. Do not retry.
- [ ] Keep bounce rate under 2%.
- [ ] Keep spam complaint rate under 0.1%.
- [ ] Remove unsubscribes immediately. Process within 24 hours max.

## Email Content Rules

- [ ] Keep cold emails between 50 and 125 words.
- [ ] Plain text only. No images in cold emails.
- [ ] No more than 1 link per email.
- [ ] No spam trigger words: free, guaranteed, act now, click here, limited time.
- [ ] One clear question per email. Not three.
- [ ] Use the recipient's first name. Personalize beyond just the name if possible.
- [ ] Subject line under 8 words.

## Sending Behavior

- [ ] Send 30 to 50 emails per inbox per day maximum.
- [ ] Randomize send times. Do not send 50 emails at exactly 9 AM every day.
- [ ] Use 3 to 5 inboxes minimum and rotate between them.
- [ ] Wait 3 to 7 days between follow ups.
- [ ] Maximum 4 to 5 emails in a sequence.
- [ ] Stop the sequence immediately when someone replies.

## Monitoring

- [ ] Check Google Postmaster Tools weekly.
- [ ] Monitor bounce rate after every campaign.
- [ ] Monitor spam complaint rate. Pause if above 0.1%.
- [ ] Check blacklists monthly. Use the [EmailQo Blacklist Checker](https://emailqo.com/email-blacklist-checker).
- [ ] Check SPF, DKIM, DMARC monthly. Use the [EmailQo SPF Checker](https://emailqo.com/spf-checker) and [DKIM Checker](https://emailqo.com/dkim-checker).

## Infrastructure Choices

| Approach | Pros | Cons |
|----------|------|------|
| Shared pools (Instantly, Smartlead) | Easy setup, no config | Your reputation depends on other senders |
| Own AWS SES (EmailQo) | Full control, own reputation | Need AWS account |
| Self hosted (Postal, Mailcow) | Maximum control | Needs DevOps skills |
| Google Workspace direct | High trust | 50 to 100 emails per day limit |

## 2026 Specific Changes

- Gmail rejects (not just spams) unauthenticated email since November 2025.
- Microsoft Outlook enforces sender requirements since April 2026.
- One click unsubscribe headers (RFC 8058) required for bulk senders.
- DMARC alignment failures now cause rejection, not just spam folder placement.
- AI spam filters detect template patterns with near perfect accuracy.

## Free Tools

- [Email Infrastructure Grader](https://emailqo.com/email-grader) scores your domain out of 100
- [SPF Checker](https://emailqo.com/spf-checker) validates your SPF record
- [DKIM Checker](https://emailqo.com/dkim-checker) validates your DKIM configuration
- [DMARC Checker](https://emailqo.com/dmarc-checker) validates your DMARC policy
- [Spam Checker](https://emailqo.com/spam-check) tests if your domain is likely to hit spam

## Contributing

Found something outdated or missing? Open an issue or submit a pull request. This checklist is updated monthly.

## About

Built and maintained by [EmailQo](https://emailqo.com). EmailQo routes cold email through your own AWS SES account. Your infrastructure. Your reputation. No shared pools. Starts at $19/mo.

[Try free for 7 days](https://emailqo.com/signup)
