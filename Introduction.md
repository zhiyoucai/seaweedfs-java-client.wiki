## 1. 说明

本节会列举所有支持的接口，以及说明该接口对应SeaweedFS的具体API。

所有的API都会有详细的javadoc供参考。

## 2. 代码样例

### 2.1 通过master角色上传文件

```java
//本段代码为了新建一个SeaweedFS连接，所有的操作都是基于连接的，以后的代码中对于这段代码不做特殊说明
ConnectionProperties connectionProperties
                = new ConnectionProperties.Builder().host("localhost").port(9333).maxConnection(100).build();
FileSource fileSource = new FileSource();
fileSource.setProperties(connectionProperties);
fileSource.startup();

//接受一个InputStream对象，并将该对象保存到SeaweedFS
File file = new File("/path/to/file");
FileInputStream fileInputStream = new FileInputStream(file);
FileHandleStatus fileHandleStatus = fileTemplate.saveFileByStream("file", fileInputStream);
```