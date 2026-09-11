<div align="center">
  <a href="https://ibb.co/S9k3J2z">
    <img src="https://i.ibb.co/7631bHq/Xuploads-new.png" alt="Xuploads">
  </a>

  <p>
    A file hosting and sharing platform built with ASP.NET (VB.NET).
  </p>
</div>

<br>

<div align="center">
  <img src="https://i.postimg.cc/DfN5j5vG/1.png" alt="Xuploads upload page" width="1000">
</div>

<div align="center">
  <img src="https://i.postimg.cc/J06J4v4r/Screenshot-2026-09-11-172813.png" alt="Xuploads results page" width="1000">
</div>

<div align="center">
  <img src="https://i.postimg.cc/XqKfYK53/image.png" alt="Xuploads download page" width="1000">
</div>

<div align="center">
  <img src="https://i.postimg.cc/4yXKwDKd/image.png" alt="Xuploads control page" width="1000">
</div>

<div align="center">
  <img src="https://i.postimg.cc/CLXhKyFN/image.png" alt="Xuploads delete page" width="1000">
</div>

<br>

# Xuploads

Xuploads is a web application for uploading, storing, sharing, downloading, and managing files.

It is built with **ASP.NET and VB.NET** and provides a configurable file-hosting environment with support for different storage backends, file access controls, expiration, file management, security features, image processing, statistics, and an API for external applications.

Xuploads is designed so that the way files are stored does not have to determine how the rest of the application works. File operations are handled through a storage-provider architecture, allowing the same application to work with different storage backends.

## Features

### Uploading

Xuploads provides several ways to get files into the platform.

* Upload files through the web interface.
* Upload files directly from URLs.
* Control which file types are allowed.
* Configure maximum file sizes.
* Configure upload storage limits.
* Configure file expiration.
* Create one-time download links.
* Apply passwords to files.
* Control uploaded files after the upload has completed.
* Replace existing files while keeping the same link.
* Add descriptions and file information.
* Apply image watermarks.
* Protect uploads with CAPTCHA and other security mechanisms.

### File access

Files can be managed through several different access rules.

* Normal downloadable files.
* Expiring files.
* One-time files.
* Password-protected files.
* Locked files.
* Frozen files.
* Geo-restricted files.
* Protected direct image links.
* Hotlink-protected files.
* Direct delete links.
* Customizable download links.
* Adjustable download waiting periods.
* QR code generation for sharing.

File access is checked on the server before the file is served. Direct image requests are also handled by the same access and file-state rules.

For protected or unavailable images, Xuploads can return the corresponding status image instead of simply exposing the original file.

### File lifecycle

Xuploads provides controls for the entire lifetime of an uploaded file.

A file can be:

* Uploaded.
* Controlled.
* Renamed.
* Protected.
* Frozen.
* Unfrozen.
* Replaced.
* Expired.
* Deleted.

File replacement can preserve the existing link, allowing a file to be updated without changing the shared address.

Expired and inactive files can also be managed through the application's management and command systems.

## Storage

Xuploads is not tied to a single physical storage location.

The storage layer is built around the `IStorageProvider` interface. The application communicates with the provider rather than directly depending on a particular storage implementation.

Supported storage backends include:

* Local filesystem storage.
* FTP storage.
* SFTP storage.
* Azure Blob Storage.

`StorageSelector` is responsible for selecting the appropriate storage provider.

This allows operations such as uploading, downloading, replacing, deleting, reading file information, and other storage-related operations to work without rewriting the application for every storage backend.

## Security

Security is built into multiple parts of the application rather than being limited to a single protection mechanism.

Xuploads supports:

* Password-protected files.
* One-time access.
* File expiration.
* File locking.
* File freezing.
* Geo restrictions.
* Hotlink protection.
* Direct-image protection.
* CAPTCHA.
* Google reCAPTCHA v2 and v3.
* Native Xuploads CAPTCHA.
* IP banning.
* VirusTotal integration.
* Azure AI image safety.
* AES encryption for stored files.

### File encryption

Xuploads can encrypt files at rest using AES.

Encrypted files use the **`.xeff`** format.

The storage abstraction allows encrypted file operations to be handled through the same storage architecture instead of requiring the application to depend on a single filesystem implementation.

### File scanning

Xuploads can integrate with VirusTotal for file scanning.

VirusTotal scanning can be configured according to the file types that should be checked.

Images can also be processed through Azure AI image safety features with configurable safety categories and thresholds.

## Image handling

Images receive their own set of features in Xuploads.

* Direct image links.
* Image watermarking.
* Protected direct-image access.
* One-time direct-image access.
* Expiration handling for images.
* Status images for unavailable or restricted files.
* Image view statistics.
* Image processing for uploaded content.

Direct image requests are not treated as an unrestricted shortcut around the normal file-access rules.

## File management

The control system allows uploaded files to be managed after they have been created.

Depending on the file and its current state, administrators or authorized users can manage:

* File name.
* File password.
* Expiration.
* File state.
* Replacement.
* Freeze state.
* File deletion.
* File access.

Xuploads also maintains information about files including identifiers, dates, sizes, upload information, source information, and storage information.

## Administration

Xuploads includes administrative tools for operating the platform and managing uploaded content.

Administrative functionality includes:

* File management.
* Upload management.
* Maintenance messages.
* Information messages.
* File reporting.
* Contact handling.
* File statistics.
* Platform statistics.
* Upload logging.
* Error logging.
* Command execution.
* Background processing.

The application uses **Hangfire** for scheduled background operations.

## Configuration

Xuploads uses a central configuration file for application settings.

Configuration covers areas such as:

* Storage.
* Upload limits.
* Allowed file types.
* Expiration behavior.
* CAPTCHA.
* Security options.
* Image safety settings.
* VirusTotal settings.
* Platform messages.
* Time settings.

Xuploads uses **UTC internally** for time-related operations. Local time is presented to administrators and users according to the configured **IANA time zone**.

## Statistics and information

Xuploads keeps information about uploaded files and platform activity.

Statistics and metadata can include:

* File size.
* File views.
* Downloads.
* Image views.
* Upload date.
* Uploader information.
* Upload source.
* File identifier.
* Storage location.

The platform also records upload and error information for operational purposes.

## Customization

The frontend is designed to be customizable without requiring the core server-side functionality to be rewritten.

Xuploads supports:

* Custom upload pages.
* Custom download pages.
* Custom file-control pages.
* Custom links.
* Additional header content.
* Additional footer content.
* Maintenance messages.
* Information messages.
* Light theme.
* Dark theme.
* UTF-8 encoding.

The application exposes file and platform information to the frontend through defined data attributes, allowing the interface to be changed while keeping important security decisions on the server.

## XUAPI

**XUAPI (Xuploads API)** provides programmatic access to Xuploads.

It allows external applications and services to interact with files without having to use the normal web interface.

### Uploading

XUAPI can be used to:

* Upload files.
* Upload files from URLs.
* Provide file metadata.
* Configure expiration.
* Configure passwords.

### File management

The API can be used to:

* Rename files.
* Replace files.
* Delete files.
* Retrieve file information.

### Integration

XUAPI can be used for:

* Automation.
* Custom applications.
* External services.
* File-management workflows.
* Integrations that need to interact with Xuploads programmatically.

## Command system

Xuploads includes a command execution system for administrative and maintenance operations.

Commands can perform operations related to file storage, synchronization, corruption handling, and other application-management tasks.

The command system is also used by background jobs where appropriate.

## Deployment

Xuploads is built for ASP.NET environments and can be deployed in environments capable of running the application.

Examples include:

* IIS.
* Kestrel.
* Docker.
* Azure App Service.
* AWS Elastic Beanstalk.
* Shared hosting environments supporting the required ASP.NET runtime.
* On-premises servers.

Deployment requirements and installation instructions will be documented separately.

## Architecture

One of the main architectural goals of Xuploads is to keep application functionality independent from the physical storage backend.

The general flow is:

```text
Xuploads
   │
   ├── Upload
   ├── Download
   ├── Control
   ├── Delete
   ├── Replace
   └── Commands
          │
          ▼
   IStorageProvider
          │
          ▼
   StorageSelector
          │
    ┌─────┼───────────┬─────────────┐
    ▼     ▼           ▼             ▼
 Local   FTP         SFTP       Azure Blob
```

This allows the same file-management logic to work across different storage environments.

## Contributing

Xuploads is an actively developed project and contributions are welcome.

Contributions can include:

* Bug fixes.
* Backend development.
* VB.NET / ASP.NET development.
* Frontend development.
* JavaScript.
* CSS.
* Testing.
* Documentation.
* Feature development.

Developers interested in contributing can submit pull requests or open issues for discussion.

## Questions and Issues

For questions, bug reports, suggestions, and development discussions, use the repository's issue tracker.

## License

Xuploads is licensed under the **MIT License**.

See [LICENSE](./LICENSE) for the full license text.
