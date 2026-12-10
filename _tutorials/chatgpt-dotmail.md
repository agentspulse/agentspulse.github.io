---
layout: article-sky
article_variant: research-review
lang: en
title: "ChatGPT Dotmail: Setup, Auto-Review Risks, and Privacy Rules"
seo_title: "ChatGPT Dotmail: Setup, Auto-Review and Privacy Rules"
description: "ChatGPT Dotmail gives Pro and Business dots a permanent @dotmail.com address. Setup steps, Auto-review reply-all risks, org slugs, and SPF/DMARC rules."
keywords: "chatgpt dotmail, dotmail, dotmail chatgpt, chatgpt dots plus"
tags: [openai, chatgpt, ai-agents, privacy]
categories: [ai-agents]
permalink: /tutorials/chatgpt-dotmail/
thumbnail: "/images/chatgpt-dotmail/cover.jpg"
og_image: "/images/chatgpt-dotmail/cover.jpg"
date: 2026-12-10
last_modified_at: 2026-12-10
author_name: "AgentsPulse Editorial Team"
cover_alt: "OpenAI product graphic showing mobile chat setup for felipe@dotmail.com with permanent-address confirmation on the left and a forwarded remodel invoice PDF reply on the right"
cover_width: 1600
cover_height: 900
zoomable_images: true
review_eyebrow: "Product guide"
research_scope: "ChatGPT Dotmail · Dec 8 launch to Dec 10, 2026 official docs"
scope_note: "OpenAI's December 8 announcement on X, ChatGPT release notes, the OpenAI Help Center guide 'Set up and use your dot's email', ChatGPT Learn's 'Message your dot' documentation, and OpenAI's Dots privacy FAQs. No independent benchmark of Dotmail delivery latency or Auto-review accuracy had been published when we checked on December 10."
dek: "OpenAI's ChatGPT Dotmail gives eligible Pro, Business, and preview Enterprise dots a permanent @dotmail.com or workspace email address without connecting Gmail or Outlook. Before claiming a handle, know the rules: handles cannot be changed later, Auto-review can send Reply-All messages to external contacts without asking, and custom domains failing SPF or DMARC drop silently."
key_takeaways:
  - "ChatGPT Dotmail is rolling out globally to Pro and Business plans, is off by default during an Enterprise admin preview, and is listed as coming soon for ChatGPT Plus."
  - "Personal handles (1 to 30 characters at @dotmail.com) and shortened Business organization slugs are permanent once confirmed; turning email off reserves the address instead of resetting it."
  - "Only the exact email address registered on the owning ChatGPT account can instruct a dot, and custom domains must pass both SPF and DMARC or messages may be rejected without a bounce notice."
  - "When you include others in To or Cc, Auto-review can send a reply to everyone—including people outside your workspace—without showing you a draft first."
  - "A dot can start a new email to its owner, cannot start a new email to anyone else, and ignores replies sent by other participants on the thread."
article_toc:
  - id: "chatgpt-dotmail-eligibility-pro-business-enterprise-and-chatgpt-dots-plus"
    label: "Plan Eligibility"
  - id: "how-to-set-up-chatgpt-dotmail-on-mobile-web-and-business-workspaces"
    label: "Setup & Org Slugs"
  - id: "chatgpt-dotmail-auto-review-and-cc-reply-all-risks"
    label: "Auto-Review & CC Risks"
  - id: "chatgpt-dotmail-vs-gmail-plugins-and-chatgpt-dots-texting"
    label: "Dotmail vs Plugins & Texting"
  - id: "chatgpt-dotmail-privacy-memory-deletion-and-eu-ai-disclosure"
    label: "Privacy, Memory & EU Rules"
  - id: "chatgpt-dotmail-troubleshooting-spf-dmarc-and-missing-replies"
    label: "SPF/DMARC & Troubleshooting"
  - id: "references"
    label: "References"
related_research:
  - url: "/tutorials/chatgpt-dots-texting/"
    title: "ChatGPT Dots Texting: iMessage and RCS Setup"
    description: "How OpenAI's phone texting beta works over Linq, who has access, and its encryption boundary."
  - url: "/tutorials/ai-agent-internal-access-security-boundary/"
    title: "When AI Agents Get Internal Access"
    description: "How per-message delegation changes the security boundary compared with full account OAuth."
  - url: "/tutorials/claude-approvals/"
    title: "Claude Approvals Without Losing Human Review"
    description: "How automatic approval policies trade off speed against human sign-off on external actions."
---
ChatGPT Dotmail gives eligible ChatGPT dots their own standalone email address—such as `alex@dotmail.com` on personal plans or `alex@acme-0042.dotmail.com` on Business—so you can forward a thread, attach an invoice, or CC your agent without connecting Gmail or Outlook to ChatGPT. OpenAI launched the feature on December 8, 2026 across Pro and Business accounts, with an admin-controlled Enterprise preview and Plus listed as coming soon. Because every address is permanent and CC'd threads can trigger automatic replies to outside recipients, the setup rules and trust boundaries matter before you turn it on.

## ChatGPT Dotmail eligibility: Pro, Business, Enterprise and ChatGPT Dots Plus

ChatGPT Dotmail is rolling out globally to ChatGPT Pro and ChatGPT Business subscribers first, runs as an off-by-default admin preview on ChatGPT Enterprise, and has no launch date yet for ChatGPT Dots Plus users. Even on eligible plans, OpenAI says the rollout is gradual, so the Email option may not appear immediately for every account.

| Plan or Dot Type | Dotmail Status (Dec 10, 2026) | Address Format | Who Controls Setup |
|---|---|---|---|
| ChatGPT Pro | Rolling out globally | `<handle>@dotmail.com` | Dot owner picks a 1–30 character handle |
| ChatGPT Business | Rolling out globally | `<handle>@<workspace-slug>.dotmail.com` (4-digit default suffix) | Owner picks handle; workspace owner may shorten slug once |
| ChatGPT Enterprise | Admin preview (off by default) | Assigned from work email | Workspace admin enables preview; planned default-on after preview unless admin opts out |
| ChatGPT Plus | Coming soon (dots themselves expanded to Plus in early Dec) | Not yet enabled | — |
| Team dots, archived dots, local-only dots | Excluded | Unsupported | Cannot enable email |

OpenAI's Help Center specifies three explicit exclusions regardless of subscription tier: team dots, archived dots, and dots that run only on your computer cannot receive a Dotmail address. For Enterprise workspaces, OpenAI states there is no confirmed end date for the preview, after which Dotmail is scheduled to become default-on for eligible workspaces unless an administrator opts out.

<p><strong>Building outside ChatGPT's plans.</strong> Dotmail ties email-triggered agent runs to a per-seat Pro, Business, or Enterprise subscription. Teams wiring their own inbound email hooks to frontier models via API often route requests through a single multi-provider gateway such as
<a href="https://www.packyapi.ai/register?aff=5W73&amp;utm_source=agentspulse&amp;utm_medium=affiliate&amp;utm_campaign=chatgpt-dotmail"
rel="sponsored nofollow noopener" target="_blank">PackyAPI</a> instead of maintaining separate vendor billing and credentials.</p>

## How to set up ChatGPT Dotmail on mobile, web and Business workspaces

To set up ChatGPT Dotmail, ask your dot in chat on mobile to create an email address, or open your dot's profile on web or the ChatGPT desktop app and go to **Customize > Contact info > Email > Set up**. Choose your handle carefully because once connected, you cannot change it.

### Personal and Business setup steps

OpenAI's Help Center lists the following sequence on web and desktop (and you can also trigger the same flow in chat on any platform):

1. Sign in to the ChatGPT account or workspace that owns the dot.
2. Select your dot's name to open its profile, then open **Customize**.
3. Under **Contact info**, select **Set up** next to **Email**.
4. Enter a handle of **1 to 30 characters** using lowercase letters, numbers, hyphens, or periods. Leading periods, trailing periods, and consecutive periods (`..`) are rejected.
5. Check the full address shown—`alex@dotmail.com` on personal plans or `alex@acme-0042.dotmail.com` on Business—and confirm **Set up** (or **Yes, connect** in chat).
6. Wait for the welcome email sent to the email address registered on your ChatGPT account.

On Enterprise workspaces, users skip step 4 and review the address automatically assigned from their work email instead.

Turning email off later (**Contact info > ••• > Turn off email**) stops inbound and outbound delivery while keeping the address reserved for your dot. Turning it back on restores the same address rather than letting you pick a new one.

### Shortening a Business workspace slug

By default, ChatGPT Business appends four random digits to your workspace name—for example `alex@acme-0042.dotmail.com`—so every workspace gets a unique subdomain. Workspace owners with Dotmail access can shorten that organization slug once:

- In ChatGPT web, open **Workspace Settings > Identity & access > Identity & provisioning > Organization identity**; if Workspace Settings opens in the Admin Console instead, go to **Sites > Sites URLs**.
- Open the **Organization slug** dropdown and pick a suggestion derived from your workspace's verified domains.
- Select **Permanently save**, check the confirmation box, and select **Permanently save** again.

The slug change is permanent. OpenAI notes that the shortened address (`alex@acme.dotmail.com`) may take time to activate, and the original 4-digit address (`alex@acme-0042.dotmail.com`) continues routing to the same dot alongside the new one.

## ChatGPT Dotmail Auto-review and CC reply-all risks

ChatGPT Dotmail does not always pause for your approval before replying to a group thread. When you place other people in **To** or **Cc**, OpenAI's Auto-review checks the planned message and verifies that the recipients match the people you included; if both checks pass, your dot can send the reply directly—including to clients or partners outside your workspace.

<img src="/images/chatgpt-dotmail/dotmail-trust-boundary.png" alt="Flowchart of ChatGPT Dotmail trust boundary: incoming mail must match the owning account email and pass SPF and DMARC or it is ignored or dropped silently; accepted mail is read in isolation from Gmail and Outlook; forwarding to the dot alone returns a private reply, whereas adding others in To or Cc goes through Auto-review and can send Reply-All without asking; cold outbound to third parties is blocked" width="1840" height="1640" loading="lazy" decoding="async" data-zoomable title="Click to enlarge">

*How ChatGPT Dotmail authenticates inbound messages and splits private forwards from Auto-review Reply-All replies, based on OpenAI's Help Center as of December 10, 2026. Diagram: AgentsPulse.*

OpenAI's own Help Center cautions that a dot "can misunderstand a request or send a reply sooner than you expect." That trade-off mirrors the broader [approval-policy boundary we examined in Claude Approvals](/tutorials/claude-approvals/): automated review speeds up routine actions while shifting the risk of a bad external send onto how narrowly you scope each request.

### Safe forwarding vs. CC delegation

- **For private answers or reviewable drafts:** forward the thread to your dot alone and write your instruction above the forwarded text—for example, `"Draft a reply for me. Don't send it."` Names and email addresses quoted inside the forwarded body do not get added to the reply.
- **When CC'ing your dot on a live thread:** expect it to reply to everyone on your To and Cc lines. ChatGPT Learn also notes that workspace settings can restrict who a dot is allowed to email.
- **When another participant replies:** your dot ignores their reply and ignores anyone they add to Cc. To feed new information back in, you must forward their message to your dot yourself with updated instructions.

### Outbound limits: proactive to you, reactive to everyone else

Dotmail separates owner notifications from external outreach. Your dot can initiate a brand-new email to **you**—for instance, sending a status report on a task you started in chat—but it cannot start a new email to anyone else from its `@dotmail.com` address, even if you ask it in chat and tell it to CC you. The only way to bring a third party into a Dotmail exchange is for you to send an email with both your dot and that recipient on To or Cc. This mirrors how event-driven agent designs such as [DeepSeek's Super-agent Router–Worker architecture](/tutorials/deepseek-super-agent-architecture/) keep external communication gated behind explicit trigger threads rather than letting background workers message arbitrary contacts.

## ChatGPT Dotmail vs Gmail plugins and ChatGPT Dots texting

ChatGPT Dotmail limits your dot to only the messages and attachments you explicitly forward or send, whereas Gmail and Outlook plugins grant inbox-wide OAuth access and [ChatGPT Dots texting](/tutorials/chatgpt-dots-texting/) connects over one-to-one iMessage or RCS in a US Pro beta. All three channels talk to the same dot and share its memory without resetting state.

| Dimension | ChatGPT Dotmail (`@dotmail.com`) | Connected Gmail / Outlook Plugin | ChatGPT Dots Texting (iMessage / RCS) |
|---|---|---|---|
| Inbox visibility | Only emails/attachments you send or forward | Full connected mailbox within granted OAuth permissions | Only texts sent to/from your dot (no other SMS/chats) |
| Sender identity | Dot's own `@dotmail.com` or workspace subdomain | Acts through your personal/work mailbox | Dot's own phone contact card via third-party relay Linq |
| Multi-party threads | Can reply to To/Cc recipients you add; ignores others' replies | Can draft/send within plugin approval rules | Strictly one-to-one; group chats unsupported |
| Cold outbound to others | Blocked from `@dotmail.com` | Possible when user approves or configures rules | Blocked (can only text owner) |
| Encryption / transport | Standard email (SPF/DMARC verified) | Provider OAuth API | Not end-to-end encrypted (routed via Linq) |
| Availability (Dec 10, 2026) | Global Pro & Business; Enterprise preview; Plus soon | Available where dots & plugins are enabled | Limited US Pro beta only |

From a security standpoint, Dotmail narrows the blast radius we analyzed in [When AI Agents Get Internal Access](/tutorials/ai-agent-internal-access-security-boundary/): you can forward a single vendor contract or travel receipt without handing an always-on agent read tokens for five years of corporate email. At the same time, Dotmail cannot automatically scan your inbox for expiring vouchers or follow up autonomously when a vendor replies—those workflows still require a connected inbox plugin or manual forwarding.

xAI's Grok Bot already uses `@mail.grokbot.com` alongside its [outbound phone calling feature](/tutorials/grok-bot-phone-calls/), and Meta's Muse uses `@muse.ai`, as Digital Trends and AI Weekly noted around launch. OpenAI binds Dotmail command authorization strictly to the owning ChatGPT account email, so external correspondents cannot issue tasks on shared threads.

## ChatGPT Dotmail privacy, memory, deletion and EU AI disclosure

OpenAI treats ChatGPT Dotmail messages and attachments like regular ChatGPT dot conversations: they can enter your dot's long-term memory—including information about other people quoted in forwarded threads—and personal accounts outside the EEA and UK with **Improve the model for everyone** enabled may have those threads used for model training. ChatGPT Business and Enterprise workspaces are excluded from model training by default.

### Mailbox deletion vs. chat and recipient copies

Asking your dot in chat to remove a message (for example, `"Delete this email from your mailbox"`, or naming the subject, sender, and date) deletes the email and its attachments from your dot's mailbox. OpenAI's Help Center specifies two copies that stay intact:

- Anything already shared in your ChatGPT chat history or an active task stays there.
- Deleting from your dot's mailbox does not delete copies in your own inbox or in other recipients' inboxes.

Before launch, privacy researcher Paul Walsh warned in Cybernews coverage that forwarding workplace threads to an agent can expose personal data belonging to people who never consented to OpenAI processing. Enterprise admins evaluating the preview should treat forwarded Dotmail threads under the same data-handling policies as pasting emails into ChatGPT, especially given how [agent safeguard failures often happen across tool boundaries](/tutorials/llm-agent-security-failure-recovery/).

### Sender name, AI disclosure line, and Recent emails

Under **Customize > Contact info > [your dot's email]**, OpenAI exposes four management controls:

- **Send as:** defaults to your dot's name (updating automatically if you rename the dot), or you can set a **Custom** display name while keeping the underlying address fixed.
- **AI disclosure footer:** every email carries an uneditable line identifying the sender as an AI assistant in ChatGPT. Telling your dot in chat to change its sign-off leaves this line intact. In the European Union, the line stays locked on; outside the EU, accounts that see a **Show email signature** toggle can turn it off.
- **Recent emails:** lists sent and received messages newest-first, though some entries show only a preview or partial recipient list. A `Sent` status confirms only that OpenAI's mail service accepted the message—not inbox delivery or read status.
- **Blocked contacts:** lets you block specific sender addresses (excluding your own ChatGPT account email). Because Dotmail currently accepts instructions only from the owner, unblocking another address still does not let that person instruct your dot.

## ChatGPT Dotmail troubleshooting: SPF, DMARC and missing replies

When ChatGPT Dotmail fails to act on an email, the cause is usually one of four documented gates: sending from an alias instead of your exact ChatGPT account email, a custom domain missing valid SPF and DMARC records, an oversized attachment, or waiting on an approval prompt inside ChatGPT.

| Symptom | Documented Cause (OpenAI Help Center) | Fix |
|---|---|---|
| Email missing from **Recent emails** on a custom domain | Domain failed **SPF** or **DMARC** authentication; OpenAI rejects unauthenticated mail to block spoofing and may not send a bounce notice | Verify both SPF and DMARC DNS records with your mail provider or domain admin, then resend |
| Dot ignores a message you sent | Sent from an email alias or secondary account instead of the exact email registered on the ChatGPT account owning the dot | Resend from the registered ChatGPT account email; confirm email is still turned on |
| Mail client rejects message as too large | Attachment exceeds provider or Dotmail message size limit | Split attachments across separate emails |
| Message appears in **Recent emails** with no reply | Dot is waiting for clarification or manual approval | Open your dot's chat and check spam/junk; ask `"Did you get my email about [subject], and do you need anything from me?"` |
| Colleague or client did not receive dot's reply | Recipient was added by someone else later on the thread, typo caused `Couldn't deliver`, or message landed in spam | Only people you placed in To/Cc are included; verify spelling in **Recent emails** and check spam folders |
| Dot refuses a chat request to email someone new | Dots cannot initiate new emails to third parties from `@dotmail.com`, even if asked to CC you | Send an email yourself to your dot with the third party on To or Cc |

### Unspecified caps and open questions

Several operational details remain unpublished in OpenAI's documentation as of December 10, 2026:

- **Sending and attachment quotas:** OpenAI confirms each dot has a sending limit and advises splitting oversized attachments, without publishing daily message counts or megabyte ceilings.
- **Enterprise audit controls:** OpenAI's Dotmail Help Center page does not document exportable audit logs or DLP integration specifics for the Enterprise preview, a gap also noted by Gadget Review.
- **Independent measurements:** Checks of OpenAI's Developer Community and technical forums on December 10 found no third-party tests of delivery latency, Auto-review false-positive rates on CC'd threads, or exact rate limits.

For related coverage of AI agents and production guardrails, browse the [AgentsPulse homepage](/). If you are activating Dotmail on a Pro or Business account today, pick a permanent handle you are comfortable exposing to clients, verify your custom domain's SPF and DMARC records before trusting critical forwards, and default to forwarding threads to your dot alone until you see how Auto-review handles your instructions.

## References

- OpenAI Help Center, ["Set up and use your dot's email"](https://help.openai.com/en/articles/20001732-set-up-and-use-your-dots-email), checked December 10, 2026
- OpenAI Help Center, ["ChatGPT release notes"](https://help.openai.com/en/articles/6825453-chatgpt-release-notes), entry "Email your dot," December 8, 2026
- OpenAI (@ChatGPT), ["You've got dotmail! Your dot can now have its own email address"](https://x.com/chatgpt/status/2130424188087533570), X, December 8, 2026
- ChatGPT Learn, ["Message your dot"](https://learn.chatgpt.com/docs/dots/channels), Email section, checked December 10, 2026
- OpenAI Help Center, ["Dots privacy, security, and safety FAQs"](https://help.openai.com/en/articles/20001529-dots-privacy-security-and-safety-faqs), checked December 10, 2026
