Though the formatting options are pretty self explanatory, here is a more in-depth description of each:

##### Use parentheses for negative values:
Sometimes, (particularly in the field of accounting) it is desirable to present negative values in parentheses, rather than indicating negativity with the sign (-) itself. Selecting this option will render, e.g., "-32.54" as (32.54).

##### Text to display for Zero Value:
Sometimes you might want your zero values to stand out as distinct exceptions in their field. For instance, you may want to specify "-0-" or "[zero]".

There is also a case wherein you need to specify something here in order to avoid a blank or null display in the case of zero (see Trim Trailing Decimal Point option below).

##### Thousands Marker / Decimal Marker
These are quite self-explanatory, and they work the same as always (without this module being installed).

##### Max. Decimal Places
This is the maximum number of decimal places to be displayed. Note that this is essentially the same selector as the one labelled "Scale" in the default formatter prior to installing this module. The reason we do not call this "Scale" is two-fold:
1. The use of the term "scale", though conventional in programming circles, is actually mathematically inappropriate. "Precision" would be a more appropriate descriptor.
2. The term "Scale" is also used in the field definition dialog, and there it is being used to determine the precision at which the value is stored in the database. This is a separate issue to that of determining how to display the value in any given output context.

##### Min. Decimal Places
This parameter is used only if you also select "Suppress Trailing Zeros" below...

##### Suppress Trailing Zeros
A typical use case:
You have a "price each" column which is multiplied by a "Quantity" column to arrive at an "extended price." This is very common for documents such as invoices, sales orders, etc. 

In this scenario it is generally desirable to display currency values with at least two decimal places (e.g., "$.10" in the case of ten cents — or "£.20" in the case of twenty p)—because $.1 and £.2 just don't look right.

If, however, the price of the item is $105.60 per 1,000 pieces, then the price each is \$.1056, which should be displayed not as \$.11, but as \$0.1056 so that the math actually "adds up."

And yet, you may not want to bore everyone with a pedantic display of "price each" values of $12.0000, $.2000, etc. So to avoid displaying a sea of zeros unnecessarily, you may set Min. Decimal Places to 2, and select "Suppress Trailing Zeros."

