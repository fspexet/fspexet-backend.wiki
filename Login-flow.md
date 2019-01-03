Client(startlogin)
1. hash pw input 
2. make req to server

Server(receivereq)
1. compare received hashed pw against salted hash in db
2. if valid
    1.    continue
4. else 
    1.    response error 401