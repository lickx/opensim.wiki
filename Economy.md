# Why have a grid economy?
Currency is the successor to the barter system. With barter we exchanged one good or service against another person's good or service. Often it was not possible to complete a deal because one party had no use for the good/service that the other person offered in return.

That's where currency comes in. It is a temporary placeholder for a good or service. That way the seller of a good/service can exchange the money given by the buyer for a good/service that is of use to the seller. This deal can always succeed. But it only works, if money keeps changing owner.

More [info](http://opensimulator.org/wiki/Money) from upstream.

# Systems available
- G$ - [Gloebit module](https://github.com/lickx/opensim-moneymodule-gloebit) - backend handled by [Gloebit](https://gloebit.com)
- your own grid currency - [opensim.currency module](https://github.com/lickx/opensim.currency) - backend handled by [Podex](https://www.podex.info/p/info-for-grid-owners.html)
- your own grid currency - [opensim.currency module](https://github.com/lickx/opensim.currency) - backend run by yourself (MoneyServer)

# Why not PayPal
- PayPal discloses the buyers' real name, email address, and home address to the merchant
- Paypal uses exorbitant commision fees, minimum of EUR 0,35 making it unsuitable for micro transactions less than EUR 1,-
- Does not integrate with the inworld economy system, only works with a LSL script that calls into the PayPal REST API
- Far too many documented cases of 'buyer protection' fraud, where buyer is granted a full refund and seller is banned from PayPal

# Example uses of currency
Inworld:
- Item sales
- Parcel sales
- Rental boxes
- Upload fees
- Group creation fees
- Tips to artists and venues
- Charity fundraising
- Custom tailored, built-to-order products
- Personal services (educational, spiritual, etc)

Website (for example using the developer API from the backend):
- Region sales
- Various services: iar/oar backups, cold storage, region rename, region relocation on worldmap, etc.
