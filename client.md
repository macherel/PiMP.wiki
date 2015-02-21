# Client part

WebSocket events


| event | parameter   | description |
|:------|:------------|:------------|
| load  | video URL   | add video to playlist |
| load  | video id    | add to playlist video corresponding to identifier |
| load  | [video URL] | add videos to playlist |
| load  | [video id]  | add to playlist videos corresponding to identifier |
| play  | void        | after "pause" event, resume video playing |
| play  | video URL   | add video to playlist and play it |
| play  | video id    | add to playlist video corresponding to identifier and play it |
| pause | void        | pause playing |
| stop  | void        | stop playing and clear playlist |