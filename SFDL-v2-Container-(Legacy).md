SFDL Container are written in XML with **UTF-8** Encoding.

### With Filelist

```xml
<?xml version="1.0" encoding="utf-8"?>
<SFDLFile xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <Description>Test</Description>
  <Uploader>Seji</Uploader>
  <SFDLFileVersion>8</SFDLFileVersion>
  <Encrypted>false</Encrypted>
  <ConnectionInfo>
    <Host>ftp.serv-u.com</Host>
    <Port>21</Port>
    <Username />
    <Password />
    <AuthRequired>false</AuthRequired>
    <!--Possible Values: AutoPassive, AutoActive, EPRT, EPSV, PASV, PASVEX, PORT-->
    <DataConnectionType>AutoPassive</DataConnectionType>
    <!--Possible Values: ASCII, Binary-->
    <DataType>Binary</DataType>
    <!--Possible Values: Stardard, UTF8, UTF7, ASCII-->
    <CharacterEncoding>Standard</CharacterEncoding>
    <!--Possible Values: Explizit, Implizit, None-->
    <EncryptionMode>None</EncryptionMode>
    <ListMethod />
    <DefaultPath>/</DefaultPath>
    <ForceSingleConnection>false</ForceSingleConnection>
  </ConnectionInfo>
  <Packages>
    <SFDLPackage>
      <Packagename>Package 1</Packagename>
      <FileList>
        <FileInfo>
          <FileName>ServUSetup.exe</FileName>
          <DirectoryRoot>/</DirectoryRoot>
          <DirectoryPath>/</DirectoryPath>
          <FileFullPath>/ServUSetup.exe</FileFullPath>
          <FileSize>20145464</FileSize>
          <FileHashType>None</FileHashType>
          <FileHash />
          <PackageName>Package 1</PackageName>
        </FileInfo>
      </FileList>
      <BulkFolderMode>false</BulkFolderMode>
      <BulkFolderList />
    </SFDLPackage>
    <SFDLPackage>
      <Packagename>Package 2</Packagename>
      <FileList>
        <FileInfo>
          <FileName>Serv-U-Gateway-Setup.exe</FileName>
          <DirectoryRoot>/</DirectoryRoot>
          <DirectoryPath>/</DirectoryPath>
          <FileFullPath>/Serv-U-Gateway-Setup.exe</FileFullPath>
          <FileSize>5405552</FileSize>
          <FileHashType>None</FileHashType>
          <FileHash />
          <PackageName>Package 2</PackageName>
        </FileInfo>
      </FileList>
      <BulkFolderMode>false</BulkFolderMode>
      <BulkFolderList />
    </SFDLPackage>
  </Packages>
  <MaxDownloadThreads>1</MaxDownloadThreads>
</SFDLFile>
```


### Without Filelist (BulkFolderMode)

In case you use BulkFolder Mode the SFDL Loader automatically retrieve all Files (also Files in Subfolders) in the specified Folder.

```xml
<?xml version="1.0"?>
<SFDLFile xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <Description>Serv-u Test</Description>
  <Uploader>Seji</Uploader>
  <SFDLFileVersion>6</SFDLFileVersion>
  <Encrypted>false</Encrypted>
  <ConnectionInfo>
    <Host>ftp.serv-u.com</Host>
    <Port>21</Port>
    <Username />
    <Password />
    <AuthRequired>false</AuthRequired>
    <DataConnectionType>AutoPassive</DataConnectionType>
    <DataType>Binary</DataType>
    <CharacterEncoding>Standard</CharacterEncoding>
    <EncryptionMode>None</EncryptionMode>
    <ListMethod />
    <DefaultPath>/</DefaultPath>
    <ForceSingleConnection>false</ForceSingleConnection>
  </ConnectionInfo>
  <Packages>
    <SFDLPackage>
      <Packagename>Serv-u Test</Packagename>
      <BulkFolderMode>true</BulkFolderMode>
      <BulkFolderList>
        <BulkFolder>
          <BulkFolderPath>/</BulkFolderPath>
          <PackageName>Serv-u Test</PackageName>
        </BulkFolder>
      </BulkFolderList>
    </SFDLPackage>
  </Packages>
  <MaxDownloadThreads>3</MaxDownloadThreads>
</SFDLFile>
```

### Encryption

Each XML tag is encryptet not the whole Document.

- Encryption is AES-128 Bit
- AES Key is the Password as MD5Hash
- The encryptet Data gets Base64 Encoded.
