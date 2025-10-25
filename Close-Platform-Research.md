# Abstract

By examining existing social networks, it is evident that most closed social networks employ largely identical measures, namely:

1. Limit the extent of dissemination: Restrict forwarding, verify highly forwarded content, and label such content.

2. User Verification: Users can verify information. The system provides verification channels for users to report suspicious information through these channels.

3. Governance and Management: Flag and monitor suspicious users and content creators based on the number, frequency, and volume of user reports. Alternatively, collaborate with third-party organisations for fact-checking.

Due to the unique nature and widespread use of closed social platforms, the system generally cannot directly conduct comprehensive content verification. Therefore, the primary design approach is to slow down the spread of rumours, thereby buying time for fact-checking or user reporting, and increasing the cost for creators of false content.

# WhatsApp / Messenger

Forwarding Restrictions: Each person may forward the same first-hand message to only 5 individuals or 1 group at any given time; second-hand messages may be forwarded to only one individual or one group at any given time.

Forwarding indicator: After a message has been forwarded more than five times in a chain, a double arrow icon will appear in the top-left corner of the message, indicating that it has been forwarded multiple times.

Search the Web: For messages forwarded multiple times, WhatsApp introduced a feature in 2020 that allows users to tap the magnifying glass icon within the message to directly search for keywords online. This helps verify the message's accuracy.

Change the Group Privacy Settings: In previous versions of WhatsApp, anyone possessing a user's phone number could directly add them to group chats. Users can now modify these settings within the app, ensuring that other users can only send invitations, and users must accept these invitations before joining group chats.

# WeChat / QQ：

Tencent, the parent company of WeChat and QQ, is using the Suzaku large model alongside related algorithms and image recognition technology to verify published content. Users or teams wishing to publish content must register a public account, and all content published within these accounts will undergo automated algorithmic checks. Additionally, for AI-generated content, users must label which parts were created by AI; otherwise, such content will be restricted from dissemination.

For suspected false content, the system will restrict its dissemination and reduce its visibility. For confirmed false information, the system will directly block links and may even take measures such as banning the source of publication.

Users may report suspicious content through channels provided by the system. Reported content may undergo manual review, and the outcome of the report will be communicated to the reporting user via in-app messaging.

All content identified as rumours and false information by the WeChat platform will have its ban results synchronised to the QQ platform, and vice versa.

Large models will directly reduce the dissemination and visibility of sensitive content, and such content will be submitted directly to a human review team for manual inspection. Examples include political, military, and international news.

In large QQ groups, the platform will directly monitor relevant content and prevent suspicious information from being disseminated within the group. Additionally, the group's sensitive word detection algorithm will directly scan the content of news or messages posted by users, reducing the visibility of messages containing sensitive terms that originate from non-official sources.

# Line

The platform primarily relies on third-party fact-checking organisations for collaboration. On the Line platform, users can upload suspicious news or information to the @linefactchecker account. The system will analyse the content and directly send it to relevant partners for review. Users can obtain comparison results in the reply comments.

# Summary

Based on the aforementioned research, it is evident that the defining characteristic of close platforms—social applications designed for one-on-one interactions or small user groups—is their primary focus on personal privacy and ethical considerations. This explains why, regarding messages disseminated on closed platforms, they can only passively await reports or proactively offer guidance, rather than directly intervening in the dissemination or detection of the messages themselves. Therefore, we can conclude that software operators or governments can only offer limited assistance. Users who wish to avoid losses from being deceived by fake news must proactively learn how to identify misinformation or cultivate the habit of maintaining rational scepticism toward any message to ensure they are not deceived.
