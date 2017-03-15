# SFDL Container (Legacy) Documentation:
The following section below describes the topics:
1. SFDL Container Encryption
2. SFDL Container Fileformat 
 
All SFDL Container are written in XML with **UTF-8** Encoding.
A container can contain either one or more packages, and the mode can be set differently for each package.

### 1. SFDL Container Encryption:

The encryption works as follows, all XML tags in the SFDL container are individually encrypted, therefore it is needed to decrypt each XML tag individually. Following this Process to decrypt:

1. Decode the encrypted XML tag with the base64 method 
2. then calculate the AES Key by generating a MD5Hash of the specified password
3. An AES 128 Bit decrypt function delivers then the decrypted XML Tag.

- Encryption is AES-128 Bit
- AES key is the password as MD5 Hash
- The encrypted data gets Base64 encoded.

### 2.1 SFDL Container with 1 Package in Bulkfolder Mode:

In case a SFDL Container is in BulkFolder Mode, the SFDL Loader v3 automatically retrieves all Files in the specified Folder and Subfolders. 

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


### 2.2 SFDL Container with 2 Packages in Filelist Mode:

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


