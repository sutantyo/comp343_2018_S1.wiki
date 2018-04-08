The topic of today's workshop is password cracking. The notes on iLearn gave instructions on using Ophcrack, but since Ophcrack works best for Windows, I thought I'd run hashcat instead. Note that you need to download the source for Ophcrack and compile it yourself if you are using Mac/Linux.

### Hash Cracking

The following are the hashes that you need to crack. These are Windows hashes, so they use NTLM.
```
alice:1024:552902031BEDE9EFAAD3B435B51404EE:878D8014606CDA29677A44EFA1353FC7:::
bob:1026:E52CAC67419A9A224A3B108F3FA6CB6D:8846F7EAEE8FB117AD06BDD830B7586C:::
carol:1028:NO PASSWORD*********************:750389E44D19835BD0F795FD78F51AD0:::
dave:1030:DB170C426EAE78BE479320D6159C73BF:A7723EE88A3819B59D4DC88D3513FB73:::
eric:1032:6D9DF16655336CA7B2A8712A9B0BE09C:0D757AD173D2FC249CE19364FD64C8EC:::
```

Hashcat uses dictionary attack, so you are going to need a good dictionary. I recommend rockyou.txt (you can get it here https://wiki.skullsecurity.org/Passwords, about 60mb)

```
hashcat -a 0 -m 1000 hash.txt rockyou.txt --potfile-disable -o <output file>
```

If you want to try md5, on Mac/Linux you can use
```
md5 -s somestring
```
and then try to crack it (put it in a file) using
```
hashcat -a 0 -m 0 hash.txt rockyou.txt --potfile-disable -o <output file>
```
or using brute force:
```
hashcat -a 3 -m 0 md5.txt ?a?a?a?a?a -o md5.solve --potfile-disable
```

### More PGP

One of the tutorial task in the coming weeks require you to send me signed and encrypted email using GPG and S/MIME. Might as well get these out of the way now. For the GPG part, you need to do the following. Instructions are on the previous week's wiki.

1. Generate GPG keypair
2. Send signed email using PGP
3. Upload PGP key
4. Obtain my key (grab the Comp343 2018 one)
5. Send me an encrypted email

### Rainbow Tables

Rainbow tables are mentioned in the lecture notes, and also used in ophcrack, so it might be worthwhile talking about it. I don't want to write a rainbow table explanation because I think this is a really good one: http://kestas.kuliukas.com/RainbowTables/

The main points are:

1. You use rainbow tables as a compromise between dictionary attack and precomputed hash table
2. You store only the start and end of chain, but you have lots of chains in the table
3. Salt destroys rainbow table (especially if you salt every password differently)

