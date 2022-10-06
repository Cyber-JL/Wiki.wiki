Let’s look in more detail how clients use HTTP to transact with web servers and their resources. An HTTP transaction consists of a request command (sent from client to server), and a response result (sent from the server back to the client). 

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:1565925092/files/httpatomoreillycomsourceoreillyimages96834.png)

### Methods
HTTP supports several different request commands, called HTTP methods . Every HTTP request message has a method. The method tells the server what action to perform (fetch a web page, run a gateway program, delete a file, etc.).

![](https://lh3.googleusercontent.com/p_hjq2vAhpWc4D1xmS69-XSFGrJuznIW_H_xOi-IZFDhvGZPrVysDRjQlexMborPBDOiiX5iYFnTteBoUe8PQrfQxZWsTzvmR2dQ6VOPOebJIYWD_G8Xfstk0a-5fsSd7E8SI43VPSzUnjriClNAGqaaPH6Z8S3_Rs1RDN2yurGcXjyiUn3t-hpDJ6wGeKa5wKTprGoEa5ts1mS6iWc4jc5X7GYXtUBYYuMf48JKCMl09EFBFMxkf-4jpNG9T7oPinU6SIlPz1Y6v-WLyQIt4c3ZkOvZNrPR6RmJV6gwAGeKwrGiECcTmk-Bb9JXPNEK8CBoLWQOmXmSo40rZkU-22HM3QS6HZ_nIQnH0uy76i0mj1RZ1o2QkeZKAFsyMrEn7wkgbzffDJNLHjgsuc8aSjgMqtOw0_zmElN070Rv8D54B4n77XyJP4RRFJIKnfQJ3qvi-jH95qiq0QgyYbm3TwtawEy4VD1OeYFpAci-9BtOPgqNGnUWLyN-nr4DiH3FWNFzSvpJrDHe1AxaAWCd1TMDK10Ha61CgPsml1hty5eQGpcX2erARAEcduHuGu-EclI7MXKKtHARh20lW2Tr9ffkLCkdax7lQT1j6arEqY31v6FbOtPDdfl3df4-z_bKXVcuR-ecyikjF5O4jrfNXVRBXvGlGFU2etbxeJj_kXJzebEPc6-hQER3q7fkA0oa2tuY7RsY-Hffx2bv9KdcSQInPjlmRzUR__bwYIVnrJZTui-jtSJ5UBdJPeOpUmusIoatBqPmV0Yz6AkBOjr9jiWkGnfBEv4Z8-2pIJ8D_KjBrHPJjnu5Bp7s14FMzwp8ODt9gWAYraXu9o7n-72sjucTVHzEpOKZRocjPAiP9LR-RpXpwI0mzsEKy9er0reAFcmx2zWUs4Dtbrd-erygnmc_5sFIAGyyzI2axya6=w651-h605-no?authuser=0)

### Status Codes
Every HTTP response message comes back with a status code. The status code is a three-digit numeric code that tells the client if the request succeeded, or if other actions are required.