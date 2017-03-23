 
              //1.VFS全局设置
        FileSystemManager fsm = VFS.getManager();
        FileSystemOptions options = new FileSystemOptions();
		//SFTP设置
		SftpFileSystemConfigBuilder.getInstance().setUserDirIsRoot(options, false);
		
		//2.根据URI来进行 获取FileObject
		String uri ="";
		FileObject fileObject = fsm.resolveFile(uri, options);
		
        //3.文件流的读写
		fileObject.getContent().getOutputStream();
		fileObject.getContent().getInputStream();
		fileObject.getContent().getRandomAccessContent(RandomAccessMode.READ);
 

第二步关键步骤的代码解读：
 VFS默认获得StandardFileSystemManager对象，执行StandardFileSystemManager.resolveFile(uri, options)  
1.根据uri解析schema,找到对应的FileProvider实现类,执行 provider.findFile （策略设计模式）   

```	//  final String scheme = UriParser.extractScheme(uri);
//省略若干代码  scheme  和FileProvider的对应关系见StandardFileSystemManager.init()方法
		//  provider.findFile(realBaseFile, uri, fileSystemOptions)  // 模板模式
```  


2.  AbstractOriginatingFileProvider的子类 有对应的FileNameParser 如：SftpFileNameParser
 //  SftpFileNameParser 解析uri为 URLFileName ,里面包含用户名密码端口等信息和文件路径；

3. AbstractOriginatingFileProvider的子类调用doCreateFileSystem获得FileSystem 
protected FileSystem doCreateFileSystem(final FileName name, final FileSystemOptions fileSystemOptions)

4.再由FileSystem 获得FileObject 

由于FileSystemManager 全局唯一，由VFS创建的单体，所以FileProvider也是单体，AbstractOriginatingFileProvider getFileSystem ， 添加了synchronized 标记；  protected synchronized FileSystem getFileSystem ；

部分代码可以修改：AbstractFileProvider中的filesystem CACHE可以使用ConcurrentMap替换原来的Map ，代码中加synchronized 的可以去掉synchronized 
Map<FileSystemKey, FileSystem> fileSystems = new TreeMap<FileSystemKey, FileSystem>();
