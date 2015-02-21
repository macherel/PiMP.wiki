# Client part

## WebSocket events

| event | parameter   | implemented | description |
|:------|:------------|:-----------:|:------------|
| load  | [video id]  | NO          | add to playlist videos corresponding to identifier |
| play  |             | NO          | Resume from pause if "pause" event previously called otherwise do nothing |
| play  | video id    | YES*        | add to playlist video corresponding to identifier and play it |
| start | video id    | YES         | same as "play" (partial) form compatibility |
| pause |             | NO          | pause playing |
| stop  |             | YES*        | stop playing and clear playlist |

\* partial implementation

## Browser events

| event          | parameter     |implemented | description |
|:---------------|:--------------|:----------:|:------------|
| pimp:begin     | DOM event     | YES        | when browser DOMContentLoaded received |
| pimp:configure | configuration | YES        | after pimp:begin |
| pimp:load      | [video id]    | NO         | when WebSocket "load" event |
| pimp:play      |               | NO         | when WebSocket "play" event |
| pimp:play      | video id      | YES        | when WebSocket "play" event |
| pimp:pause     |               | NO         | when WebSocket "pause" event |
| pimp:stop      |               | YES        | when WebSocket "stop" event |
| pimp:stopped   |               | YES        | when player stopped (send by vlc.player module) |
| pimp:end       | DOM event     | YES        | when browser unload event |