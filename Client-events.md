| Event         | Client        |Editor         | UI Manager    | Renderer      |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|               |               |               |               |               |
| requestTileset | | | drawProgressBar<br/>updateProgressBar<br/>hideProgressBar | downloadColorTileset<br/>generateGrayscaleTileset<br/>emitEvent('tilesetReady') |
|tilesetReady|request gameEngine<br/>from server<br/>using WebSocket|request gameEngine<br/>from server<br/>using WebSocket|               |
|engineReceivedFromServer|initialize gameEngine<br/>emitEvent('requestCrawlUi')|initialize gameEngine<br/>emitEvent('requestEditorUi')|               |
