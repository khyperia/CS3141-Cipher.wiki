Welcome to the CS3141-Cipher wiki!

Ryan - just before here "return new ClientCon(tcpClient, writer, nick, pubkey);" add the user to the db. Everyone authenticated should be added to db so another user can get their pubkey to send them a message.
If the username is already in the db with a different public key, then don't allow the user to connect. IF the username is in the db with the same public key, then all is good, let them auth.