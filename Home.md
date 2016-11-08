Welcome to the shopparser wiki!

Shopparser extracts address token from shop name

name = "세븐일레븐 천안수신장산점"
address = "충남 천안시 동남구 수신면 장산리 252-5"
then shopparser should make output like
num_tokens = 3
tokens = ["천안", "수신", "장산"]

name = "세븐일레븐 수신장산점"
address = "충남 천안시 동남구 수신면 장산리 252-5"
then shopparser should make output like
num_tokens = 2
tokens = ["수신", "장산"]

name = "세븐일레븐 장산점"
address = "충남 천안시 동남구 수신면 장산리 252-5"
then shopparser should make output like
num_tokens = 1
tokens = ["장산"]
