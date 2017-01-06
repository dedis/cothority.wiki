# RandHound

RandHound is a client/server protocol for producing public verifiable 
randomness. RandHound enables a client to “scavenge” public randomness from an 
arbitrary collection of servers, combine the random strings, and present this 
collective randomness to any third party, together with a protocol transcript 
to proof that the randomness is good and unbiased provided a given threshold 
of servers are honest. 

There is a paper at https://eprint.iacr.org/2016/1067 covering the details
of the protocol.