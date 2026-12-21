# paperless-printer

A virtual printer that feeds Paperless-ngx: print from a phone or a desktop and
the document shows up in Paperless' consume directory a few seconds later.

Images are built with Nix in the
[paperless-printer](http://git.nemesis.home.arpa/jerome/paperless-printer) repo
and pushed to the Gitea container registry; this directory is deploy config
only.

```
image: git.nemesis.home.arpa/jerome/paperless-printer:latest
```

## Requirements outside this repo

- **Port 631/tcp** is open on the host (`nixos: hosts/NEMESIS/configuration.nix`).
- **The host's avahi advertises the printer**
  (`nixos: hosts/NEMESIS/printing.nix`). Without it the printer still works from
  any client that is given the URL directly, but phones will not discover it.

## Clients

- **Linux (Firefox, LibreOffice, …)**: add `ipp://nemesis:631/printers/paperless`
  in the system print dialog, or print from the CUPS queue list once added.
- **iOS/macOS**: appears as an AirPrint printer.
- **Android**: appears in "Default Print Service"; Android sends PWG raster,
  which the image converts to PDF.

## Manual setup on a Linux client

```sh
lpadmin -p paperless -E -v ipp://nemesis:631/printers/paperless -m everywhere
lp -d paperless some-file.pdf
```

`-m everywhere` is right here: the queue is IPP Everywhere-shaped, so no driver
package is needed.

## Checking it

```sh
lpstat -h nemesis:631 -p paperless          # queue exists and is idle
lpstat -h nemesis:631 -l -p paperless       # formats the queue accepts
ls ../../volumes/paperless-ngx/consume      # print-<epoch>-*.pdf while consuming
```
