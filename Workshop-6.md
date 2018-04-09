## GPG Encryption

If you are using a Mac, I recommend downloading the whole GPG suite from https://gpgtools.org/, since in one of the coming tutorials you will be using GPGMail (much better than using Thunderbird, imo). If you don't want to install anything big, you can also use brew to install it:
```
brew install gpg2
```
(make sure it's gpg2, not gpg1 or gpg!). It's running GnuPG 2.2.5

### Creating personal key pair:
```
gpg --full-generate-key
```
You will be prompted for a password. Please remember the password, or your key is as good as gone. If you use `gpg --gen-key` as per tutorial note, you won't be asked many of details. 

For Mac, the keys are normally stored in `~/.gnupg`, but if you want to export a key, you can using:
```
gpg --export -a "email"
```
where "email" is the email associated with a key (you can use username as well, but I prefer using email, more precise". The above command actually outputs the key to the console, so it might be more useful to pipe it (sends the output) to a file, e.g. if you want the public key to be in a file public.key:
```
gpg --export -a "email" > public.key
```
And to import key:
```
gpg --import otherkey.asc
```
You can export secret key, but I wouldn't recommend it?
```
gpg --output mysecretkey.pem --armor --export-secret-keys "email"
```

### Deleting a key pair:
In case you ignore the above and use `gpg --gen-key` anyway, then you can delete whatever key you created using
```
gpg --delete-secret-keys "email"
gpg --delete-key "email"
```
I think you can also use username, but I find email to be more exact anyway (two people can have the same name, but they're unlikely to have the same email). 
By the way you have to delete the private key first. 

To list the existing keys, you can use
```
gpg --list-keys
```

### Encrypting a file

You only have one public key, so you will only be able to encrypt a file to yourself:
```
gpg --recipient "email" --output filename.gpg --encrypt filename.type
```

### Decrypting a file
```
gpg --decrypt filename.gpg
```
You will be asked for your password. However, it should be cached, so if you try to decrypt again, it won't ask you the 2nd time.

### Using symmetric encryption
```
gpg --output filename.sym --symmetric filename.type
```
You will be asked to enter a password (the secret key). The decryption step is as above.

For GnuPG level of trusts, the following SO threads might be useful:

* https://security.stackexchange.com/questions/69062/what-is-the-difference-between-full-and-ultimate-trust/69063
* https://security.stackexchange.com/questions/41208/what-is-the-exact-meaning-of-this-gpg-output-regarding-trust


### Communicating with SKS keyserver

In later weeks you will be required to post your public key online (as well as obtaining my public key). 

The main pool is at: http://pool.sks-keyservers.net:11371/. To get my public key, make sure it is the one with 2018 S1 Comp343 on it.

You can do this from your GPG key manager as well (GNU keychain), or from the command line:

To search the server for a key:
```
gpg --keyserver pool.sks-keyservers.net --search-keys <search string>
```
or, if you know the key id:
```
gpg --keyserver pool.sks-keyservers.net --recv-key <key id>
```
to upload your key
```
gpg --keyserver pool.sks-keyservers.net --send-key <key id>
```

The big list

* [x] cera
* [ ]