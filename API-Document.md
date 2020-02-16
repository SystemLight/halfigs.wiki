# info

## stat(path: string): Promise<IInfoMessage<Stats>>;

返回Stats信息.

* `path`: 指定文件路径.

## exists(path: string): Promise<IInfoMessage>;

返回文件或文件夹是否存在.

* `path`: 指定文件或文件夹路径.

## readFolder(dirPath: string): Promise<IInfoMessage<string[]>>;

返回文件夹包含内容的列表.

* `dirPath`: 指定文件夹路径.

# create

## createFile(filePath: string, data?: any): Promise<IOptionMessage>;

创建一个文件.

* `filePath`: 指定文件路径.

* `data` *(可选)* : 写入文件的内容.

## createFile(filePath: string, data?: any): Promise<IOptionMessage>;

创建一个文件.

* `filePath`: 指定文件路径.

* `data` *(可选)* : 写入文件的内容.

## createNestedFile(filePath: string, data: any): Promise<IOptionMessage>;

创建一个文件，如果目录不存在可以会自动递归创建.

* `filePath`: 指定文件路径.

* `data` *(可选)* : 写入文件的内容.

## createFolder(dirPath: string): Promise<IOptionMessage>;

创建一个文件夹

* `dirPath`: 指定文件夹路径.

## createNestedFolder(dirPath: string): Promise<IOptionMessage>;

创建一个文件夹，如果目录不存在可以会自动递归创建.

* `dirPath`: 指定文件夹路径.

# copy

## move(oldDirPath: string, newDirPath: string): Promise<IOptionMessage>;

移动文件或文件夹到另一个位置.

* `oldDirPath`: 指定源路径.

* `newDirPath`: 指定目标路径.

## copyFile(oldFilePath: string, newFilePath: string): Promise<IOptionMessage>;

复制文件到另一个位置.

* `oldFilePath`: 指定源路径.

* `newFilePath`: 指定目标路径.

## copyFolder(oldDirPath: string, newDirPath: string): Promise<IOptionMessage>;

复制文件夹到另一个位置，如果目录不存在可以会自动递归创建..

* `oldDirPath`: 指定源路径.

* `newDirPath`: 指定目标路径.

## cp(oldPath: string, newPath: string): Promise<IOptionMessage>;

复制文件夹或文件到另一个位置，如果目录不存在可以会自动递归创建.

* `oldPath`: 指定源路径.

* `newPath`: 指定目标路径.

# remove

## removeEmptyFolder(dirPath: string): Promise<IOptionMessage>;

删除空文件夹.

* `dirPath`: 文件夹路径.

## removeFile(filePath: string): Promise<IOptionMessage>;

删除文件.

* `filePath`: 文件路径.

## removeFolder(dirPath: string): Promise<IOptionMessage>;

删除文件夹，不管是否存在文件.

* `dirPath`: 文件夹路径.

## rm(path: string): Promise<IOptionMessage>;

删除文件或文件夹，不管文件夹是否存在文件，rm -rf.

* `path`: 路径.




