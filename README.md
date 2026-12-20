# paraxit-files

Public file hosting for the **PARAXiT** iOS app.

KeyAuth does not store files — it only stores the *link* and proxies the
download. So the actual file lives here as a GitHub Release asset, and the
direct URL is registered on the KeyAuth **Files** page.

## How to publish a new file

1. Go to **Releases** -> *Draft a new release*
2. Tag it, e.g. `files-v2`
3. Drag & drop the file into the assets box
4. **Publish release**
5. Right-click the uploaded asset -> *Copy link address*

The URL looks like:

```
https://github.com/parzi7alexe-spec/paraxit-files/releases/download/files-v2/yourfile.zip
```

6. Paste it on https://keyauth.cc/app/?page=files (tick **Authenticated**)
7. Save and note the **File ID**

The app then downloads it through KeyAuth, so users only ever talk to
`keyauth.win` and never see this link.