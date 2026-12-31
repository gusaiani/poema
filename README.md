# poe.ma

Source for [www.poe.ma](https://www.poe.ma) — Poema Parceria de Investimentos.

<img src="images/screenshot.png" width="400">

Static site. No build step. Deploy via `scp` to the server.

## Email signup

`inscrever.html` posts directly to the Mailchimp audience. The hidden `tags` input holds the numeric ID of the "Interessados" tag, so every new signup joins that group and receives its emails. If the tag is recreated in Mailchimp, update the ID in the form.
