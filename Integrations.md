The host manages optional integrations from the active session’s advanced settings.

| Integration | What it does |
| --- | --- |
| Private messages | The guest can send short text to the host workspace after a grant. |
| Local speech | The host can read a message aloud using an installed voice for the interface language. |
| Spotify | The host connects an eligible account and approves guest playback or track requests individually. |
| Tab audio | The host chooses a local output device for current media elements in the selected Azar tab. |
| OBS | A local relay can provide a read-only browser source that shows a brief marker. |

## Spotify

Register the redirect URI shown by the host workspace in your Spotify developer application. Enter the client ID and authorize the playback scope. Account, app and quota eligibility apply. The host can search for a requested track and approve a result for the active queue. Spotify tokens and search results stay in the browser. Pause or a lost connection clears the local authorization and pending requests.

## Local audio and OBS

Audio selection affects only media elements present when it is applied. The host can restore their original outputs or reload the tab if the browser cannot confirm restoration. The relay carries no media stream.

OBS requires a local relay. Add the private browser source link in OBS and inform viewers before displaying the marker. Reloading the source requires a new link. Stop the overlay or pause the session to invalidate its pairing.

[Sessions](Sessions) · [Privacy and security](Privacy-and-security)
