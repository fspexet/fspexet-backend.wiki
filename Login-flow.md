Client(startlogin)
    hash pw input
    make req to server
Server(receivereq)
    compare received hashed pw against salted hash in db
    if valid
        continue
    else 
        response error 401