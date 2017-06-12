| Event         | Client        |Editor         | UI Manager    | Renderer      |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|               |               |               |               |               |
| [onload]      |**emit 'requestTileset'**|**emit 'requestTileset'**|               |               |
| request Tileset | | | handle Progress Bar during download | download Tileset<br/>**emit 'tilesetReady'** |
|tileset Ready|request gameEngine<br/>from server<br/>using WebSocket|request gameEngine<br/>from server<br/>using WebSocket|               |
|engine Received From Server|initialize gameEngine<br/>**emit 'requestCrawlUi'** |initialize gameEngine<br/>**emit 'requestEditorUi'** |               |
| request CrawlUi|               |               | draw Crawl UI<br/>(canvases, char panels)<br/>**emit 'windowReady'**|               |
| request EditorUi|               |               | draw Editor UI<br/>(canvases, tile atlas, physics editor)<br/>**emit 'windowReady'**|               |
| window Ready|**emit 'initCrawl'**|**emit 'initEditor'**|               |               |
|    init Crawl|               |               | refresh heroes and mobs panels | draw level on canvases |
|    init Editor|               |               | ? | draw level on canvases |
