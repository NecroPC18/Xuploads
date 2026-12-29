<div align="center">
  <a href="https://ibb.co/S9k3J2z">
    <img src="https://i.ibb.co/7631bHq/Xuploads-new.png" alt="Xuploads">
  </a>
  <p>A file hosting and sharing platform built with ASP.NET and VB.NET.</p>
</div>

<div align="center">
  <img src="https://i.postimg.cc/XNcPKJpY/image.png" alt="Xuploads default upload page" width="1000">
</div>

<div align="center">
  <img src="https://i.postimg.cc/RVYLw5Q0/image.png" alt="Xuploads default upload results page" width="1000">
</div>

<div align="center">
  <img src="https://i.postimg.cc/pX3KpQR2/image.png" alt="Xuploads default download page" width="1000">
</div>

<div align="center">
  <img src="https://i.postimg.cc/4yXKwDKd/image.png" alt="Xuploads file control page" width="1000">
</div>

<div align="center">
  <img src="https://i.postimg.cc/CLXhKyFN/image.png" alt="Xuploads delete page" width="1000">
</div>

# Xuploads

Xuploads is a file hosting application written in VB.NET using ASP.NET. It lets people upload files, share them through links, and manage them after upload. Users do not need to create an account to use the upload and sharing workflow.

The application can store files locally or use a remote storage provider. Uploading, downloading, replacing, and deleting files are handled through the storage layer, so those operations do not need a separate implementation for each provider.

## Uploading

Files can be uploaded through the web interface or imported from URLs. Upload settings can be used to restrict file extensions, set size and storage limits, and define how long files remain available.

Other upload options include:

- Multiple-file uploads.
- Password-protected files.
- One-time download links.
- File descriptions and metadata.
- Image watermarking.
- CAPTCHA protection.
- VirusTotal scanning and Azure AI image-safety checks, when configured.
- Replacing an existing upload while keeping its share link.

The `max_uploads_count` setting controls the number of files accepted in an upload. Setting it to `0` removes that count limit.

## Sharing and access

A file can be shared as a normal download or with additional restrictions. Xuploads supports:

- Password-protected and expiring links.
- One-time download links.
- Locked and frozen files.
- Geographic restrictions.
- Hotlink protection.
- Protected direct-image links.
- Direct delete links.
- Customizable link query strings for supported control, delete, and direct-image pages.
- Configurable download waiting periods.
- QR codes for sharing.

Each generated one-time link has its own usage state. Using one link does not consume other one-time links created for the same file.

Access checks are performed by the server before a file is served. Direct-image requests follow the same file restrictions; they are not an unrestricted route to the original image. When an image cannot be shown, Xuploads can return a status image instead. Direct-image links can also be included in the upload results.

## Managing files

After an upload, the file's control link can be used to manage its settings. Depending on the current file state, this can include changing its name or password, adjusting its expiration, locking or freezing it, replacing its contents, or deleting it.

Replacing a file can keep the existing share link, so people using that link do not need a new URL. Files can also expire and be handled by the application's maintenance jobs.

## Storage

Xuploads uses the `IStorageProvider` interface for file operations. `StorageSelector` selects the configured provider. The supported providers are:

- Local filesystem
- FTP
- SFTP
- Azure Blob Storage

The same application-level operations are used with these providers, including upload, download, replacement, deletion, and retrieving file information.

Each uploaded file has its own storage directory and a `manifest.txt` file containing file metadata. The public file identifier is separate from the internal filename used by a storage provider.

The basic file-storage process does not require a central SQL database. An optional Microsoft Access database can be used for additional records such as logs and contact information.

## Security and scanning

Xuploads has several layers of file and upload protection:

- Native Xuploads CAPTCHA.
- Google reCAPTCHA v2 and v3.
- IP banning.
- Password protection, expiration, and one-time access.
- File locking and freezing.
- Geographic restrictions and hotlink protection.
- Protected direct-image access.
- VirusTotal file scanning.
- Azure AI image-safety checks.
- AES encryption for stored files.

VirusTotal scanning can be configured for selected file types. Azure AI image-safety checks use configurable categories and thresholds.

### Encrypted files

Xuploads can encrypt stored files using AES-CBC. Encrypted files use the `.xeff` extension. The encryption key and IV are configured by the administrator and protected in `config.txt` using Windows DPAPI. Encrypted-file operations use the same storage-provider layer as other files.

## Image handling

Images can be shared through direct links, subject to the same access rules as other files. Image-related features include watermarking, expiration, one-time access, protected direct-image links, and status images for unavailable or restricted content.

Xuploads records image views separately from regular file views and downloads. Direct-image links are also available from the upload results.

## Administration and maintenance

The administration tools cover file and upload management, maintenance and information messages, reports, contact handling, platform and file statistics, and upload and error logs.

Xuploads includes a command system for maintenance and storage-related work. Commands include `resync`, `resyncdb`, and `handlecorrupt`. Scheduled background tasks, including cleanup work, are handled through Hangfire.

## Configuration and time zones

Application settings are kept in the central `config.txt` file. It contains settings for storage providers, upload limits, allowed file types, expiration, CAPTCHA, encryption, security checks, image-safety options, VirusTotal, and platform messages.

Xuploads uses UTC internally for time-related operations. Times shown to users and administrators are converted using the configured IANA time zone.

## Statistics and logs

Xuploads records file and platform activity. Available information includes file size, views, downloads, direct-image views, upload date, uploader, upload source, file identifier, and storage provider.

Upload and error logs are available for administration and troubleshooting. Additional logging and contact records can be stored in the optional Access database.

## Frontend customization

The frontend can be customized without moving file-access decisions into the browser. Xuploads supports:

- Renaming supported pages by setting their replacement names in `config.txt` (including the download, control, delete, and upload-result pages).
- Custom query strings for supported control, delete, and direct-image links.
- Additional header and footer content.
- Maintenance and information messages.
- Light and dark themes.
- Open Graph metadata for link previews.
- Progressive Web App (PWA) support.
- Google Analytics and Google Translate integration.
- UTF-8 encoding.
- Customize the markup of web pages as needed, as long as the IDs of elements with runat="server" remain unchanged.
The frontend receives file and platform information through defined data attributes. File-access checks remain on the server.

## APIs and extensions

### XUAPI

XUAPI is the Xuploads API. It allows external applications and services to work with files without using the web interface.

The API supports:

- Uploading files and importing them from URLs.
- Supplying file metadata.
- Setting passwords and expiration.
- Renaming, replacing, and deleting files.
- Retrieving file information.

It can be used for automation, custom applications, and services that need to manage files programmatically.

### Plugin API

Xuploads also provides a plugin API for extending the application. Though, it's not stable nor released yet.

## Deployment

The current Xuploads application is built on ASP.NET and .NET Framework 4.8.1. Its documented deployment target is Windows with Internet Information Services (IIS) and the required .NET Framework runtime.

This README lists IIS on Windows as the deployment target. Other hosting models are not listed here as supported deployment options.

## Contributing

Contributions and issue reports can be submitted through the repository's issue tracker. Relevant areas include VB.NET and ASP.NET development, frontend work, JavaScript, CSS, testing, and documentation.

## License

Xuploads is licensed under the **MIT License**. See [LICENSE](./LICENSE) for the full license text.
