Rough thoughts:

1. use HTTPS
2. send tokens as cookies marked as HTTP & secure
3. always send both access token (short lived) and refresh token (long lived), both `jwt`s
4. authorize using following protocol:
  1. check access token expiration:
    a. valid: authenticated
  2. check refresh token expiration:
    a. expired: 403
  3. check refresh token against black list:
    a. blacklisted: 403
  4. refresh access token, **optionally** bump `ttl` of refresh token
  5. continue on with logic