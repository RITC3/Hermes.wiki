# Hashing conventions
Two forms of hashing will be used throughout this project. The two hashing scenarios are password hashing and general purpose hashing.

## Password Hashing
All passwords will be hashed with the `argon2` algorithm via `passlib`. [Argon2](https://password-hashing.net/#argon2) was the winner of the 2015 Pasword Hashing Competition. Please use the settings in the following example.

```Python
from passlib.hash import argon2
password_hash = argon2.using(time_cost=160, memory_cost=10240, parallelism=8).hash(password)
```

## General Purpose Hashing
All other data will be hashed with SHA-512 via `hashlib`. Please use the following code to create and verify a hash.

```Python
import hashlib

m = hashlib.sha512()
m.update(data)
digest = m.digest()

if digest == stored_digest:
    return True
else:
    return False
```