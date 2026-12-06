# Naru for Claude

Work on your [Naru](https://naru.pub) website from a conversation with Claude.
Naru hosts personal websites at `<name>.naru.pub` or your own domain. With this
plugin, Claude can look through your site's files, edit and add pages, upload
images, and add things visitors can use, such as a guestbook, a blog or
comments, saved with the Naru Data SDK.

The plugin adds the Naru connector (`https://naru.pub/mcp`) and the `naru`
skill. After installing it, connect Naru from the Connectors tab and choose
read-only or editing access. Database documents, which can hold what your
visitors wrote, are a separate permission that stays off unless you turn it
on. The connector needs the Naru supporter plan.

The plugin itself stores nothing and runs no code on your computer. Through
the connector, Claude sends naru.pub the file paths and contents it reads and
writes on your site, the collections it declares and, if you allow database
documents, the documents it reads and writes. Naru doesn't receive your
conversations with Claude. See [Naru's privacy policy](https://naru.pub/privacy)
and [Naru's MCP guide](https://naru.pub/docs/mcp).

The ChatGPT version: https://github.com/naru-pub/plugin-chatgpt.
License: MIT, in [LICENSE.md](LICENSE.md).
