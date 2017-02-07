### Big Picture

- The goal of CrypTag as a project is to create an ecosystem of CrypTag-based apps that puts the user in control of where their data is stored -- a local folder, Dropbox, Sandstorm, their own server, etc -- and that stores data in such a form that any CrypTag-based app can access it.

- CrypTag stores data in Rows, and each Row is tagged with several tags (generally 5-10)
  - Tags are either manually added by users (e.g., "programming" or "book"), added by apps (e.g., "type:chatroom" or "type:chatmessage"), or automatically added by CrypTag itself (e.g, a unique `id:...` tag, and a `created:...` tag containing a timestamp)

- Every Row is stored in a different file
  - This makes most apps automatically concurrency-safe; concurrent writers to the same _folder_ is safe, whereas concurrent writers to the same _file_ would _not_ be safe

- Files (both Rows and TagPairs) are never modified; they are treated as immutable
  - To create a new version of something, you should typically create said new version then delete the old version

- CrypTag stores everything on disk in (NaCl-)encrypted form; data never touches disk unencrypted unless it is explicitly exported, even when stored on a trusted machine


### Data Types

- **TagPair**
  - Each TagPair consists of a _PlainTag_ and a _RandomTag_
  - A _PlainTag_ is human-readable, human-meaningful, and often human-created (e.g., "type:password")
  - A _RandomTag_ is a randomly-generated string (e.g., "b0u5mxpzq") that is paired with a _PlainTag_

```golang
type TagPair struct {
	PlainEncrypted []byte    `json:"plain_encrypted"`
	Random         string    `json:"random"`
	Nonce          *[24]byte `json:"nonce"`

	plain string
}
```

- **Row**
  - A Row consists of _data_ and one or more _RandomTags_
  - In most cases, Rows are stored as ciphertext in files (though a imgur.com Backend is planned, which will store Row data in PNGs and use imgur.com and other image-hosting services as a chat server and more)
  - In most cases, a Row's filename is made up of several dash-separated _RandomTags_ (e.g., "go05xs0wv-lm8h37784-4w9dd4jm6-1r2aj7jsr-dyavuh7jn-5tj69nrqc-51jydlqk3")
  - The server knows which _RandomTags_ each Row is tagged with, since the server knows each filename as stored on disk, but can't immediately tell which _RandomTags_ correspond to which _PlainTags_
      - If the server knows which app the client is using, and which tags that app uses (e.g., "type:chatmessage"), simple frequency analysis can determine which _RandomTags_ correspond to which _PlainTags_
      - Human-generated tags (e.g., "programming" or "visa") are 
  - **The server's ability to see these _RandomTag_-containing filenames is fundamentally what enables server-side search**

```golang
type Row struct {
	Encrypted  []byte    `json:"data"`
	RandomTags []string  `json:"tags"`
	Nonce      *[24]byte `json:"nonce"`

	decrypted []byte
	plainTags []string
}
```

### Other Major Concepts

#### Backends

A **Backend** is where CrypTag stores data.  A Backend is basically just a folder, but that folder can be local, or behind a webserver/API.  Currently the Backend types are: `FileSystem` (a local folder), `DropboxRemote` (which uses Dropbox's API), and `Webserver` (which talks to the `cryptag-webserver` web app either directly or with `cryptag-webserver` running on [Sandstorm](https://sandstorm.io/)).

### Upshots

* If you create a `FileSystem` Backend, and its base folder is contained in your ~/Dropbox folder, then CrypTag + Dropbox gives you free, secure file syncing, and enabling you to securely access all your files, documents, passwords, and whatever other data you store in that Backend from all your devices.

* Currently, CrypTag is doing richer searches on _encrypted_ data sitting in Dropbox that it's possible to do on _unencrypted_ data sitting in Dropbox, because Dropbox's API only lets you search for files based on their filename, and the filenames are where CrypTag stores the RandomTags anyway.