Optional modules are available in the host session's advanced settings.

| Module | Behavior |
| --- | --- |
| Private messages | Guest messages appear in the host workspace after permission is granted. |
| Local speech | The host chooses when to read a message aloud using an installed voice. |
| Spotify | Host connects an authorized account and approves each guest request. |
| Tab audio | Host selects an available local output device for the active tab. |
| OBS | A local relay can provide a read-only browser source with a brief static marker. |

## Spotify

Register the displayed redirect URI in your Spotify developer application and enter its client ID in the host workspace. Authorize the requested playback access. Spotify account and app eligibility requirements apply. Guest playback and track requests require host approval; no audio is streamed by Azar Remote.

## Local audio and OBS

Audio selection affects existing media elements in the chosen tab. Restore the original output when finished. OBS is available only on a local relay; use the private browser source link and inform viewers before displaying a marker. Reloading the source requires a new link.
