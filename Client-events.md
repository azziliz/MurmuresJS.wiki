| Event         | Client        |Editor         | UI Manager    | Renderer      |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|               |               |               |               |               |
| requestTileset | | | handle Progress Bar during download | download Tileset<br/>**emit 'tilesetReady'** |
|tilesetReady|request gameEngine<br/>from server<br/>using WebSocket|request gameEngine<br/>from server<br/>using WebSocket|               |
|engineReceived FromServer|initialize gameEngine<br/>**emit 'requestCrawlUi'** |initialize gameEngine<br/>**emit 'requestEditorUi'** |               |
