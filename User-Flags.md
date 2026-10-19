If we look at [this document](https://github.com/djphil/oshelpful/blob/master/HELPFUL.md) we can see that some flags related to land access can be set for users:

- 4 (0x04): The avatar has provided payment info and is therefore identified (user profile will show Payment info on file)
- 8 (0x08): The avatar has made at least one successful payment using their payment info (user profile will show Payment info used)
- 32 (0x20): The avatar has been age verified using some external service (like LL's Aristotle). (this flag isn't  visible on the user profile)

This UserFlags field resides in the UserAccounts table and is by default 0 for all user accounts

We can set these flags with mariadb/mysql; note that the following SQL statements REPLACE whatever the UserFlags was before for the given user:

Payment info on file only (4):
```
update UserAccounts SET UserFlags = 4 WHERE FirstName='Test' AND LastName='User';
```
Payment info on file and used (4+8):
```
update UserAccounts SET UserFlags = 12 WHERE FirstName='Test' AND LastName='User';
```
Adult verified only (32):
```
update UserAccounts SET UserFlags = 32 WHERE FirstName='Test' AND LastName='User';
```
All three flags (4+8+32):
```
update UserAccounts SET UserFlags = 44 WHERE FirstName='Test' AND LastName='User';
```

# Using the flags in land access management
Land access can be restricted to:
- 18+ Adult verified
- Payment info on file (PIOF)

In OpenSim/lickx, this can be enforced for both estate and parcel access.
When visitors who don't meet the conditions try to access a parcel with these flags, they will see and bump into banlines.
On upstream OpenSim, the flags can only be enforced for estates, not parcels.

Caution: The adult verified and PIOF flags of hypergrid visitors are not visible to a simulator. That means hypergrid visitors will always be blocked out of parcels that require PIOF and/or 18+. Most grids don't even correctly set these flags on their users.

# Using the flags in scripted objects
Get the status using [llRequestAgentData()](https://wiki.secondlife.com/wiki/LlRequestAgentData).

Caution: the constants below only exist on OpenSim/lickx and Second Life. To make the script run on upstream or other forks, use the numerical value, not the constant name (see comments).  
Caution2: The result of DATA_PAYINFO will only return a meaningful value for local grid users, for hypergrid users it will always return 0 (aka no PIOF)  

```
key g_kDataRequest;

default
{
    touch_end(integer i)
    {
        key kID = llDetectedKey(0);
        g_kDataRequest = llRequestAgentData(kID, DATA_PAYINFO); // DATA_PAYINFO = 8
    }
    
    dataserver(key kRequest, string sData)
    {
        if (kRequest == g_kDataRequest)
        {
            integer i = (integer)sData;
            if (i & PAYMENT_INFO_ON_FILE) llOwnerSay("Payment info on file"); // PAYMENT_INFO_ON_FILE = 1
            if (i & PAYMENT_INFO_USED) llOwnerSay("Payment info used");       // PAYMENT_INFO_USED = 2
        }
    }
}
```

There exists no scripted method to find out if someone is age verified, not even in Second Life.
