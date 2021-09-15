## CMS Resource request workflow

![product-graph](https://user-images.githubusercontent.com/7603566/133490449-29b11ae0-b7e8-41a0-8ba4-2f0412a06a08.png)

Each large white box denotes a channel.  Each module within the boxes is colored according to the convention:

- *Blue*: Source
- *Purple*: Source proxy
- *Yellow*: Transform
- *Pink*: Logic engine (only shown for `cms_resource_request`; all others unconditionally return `True`)
- *Green*: Publisher

The arrows show the direction of data flow: 

- *Dashed blue lines*: Communication across processes
- *Red solid lines*: Communication within the same process.  

