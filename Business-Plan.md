# Objectives of Tensaku Project

Provide a service that allows easy proofreading of documents.  Guaranteed native English which will clearly convey the publications message.  It should be a simple and smooth process that requires little maintenance and allows for easy access to both clients and proofreaders/translators.


## Competition

[http://www.proof-reading-service.com/en/prices/](http://www.proof-reading-service.com/en/prices/)
http://www.japanese.clearscience.net/

## Overall Flow

### Registration

A user would register with [[google]].
[[Store]] the user's [[email]].

Confirm the [[first name]] received from google. _optional_

### Upload process:

Two options to upload a file:
* typical [[file upload]] to server: need some [[storage]]
* [[google drive link to file]]
* dropbox [[Future Work]]

The file gets uploaded, server will [[process the file]] there.

[[process the file]] includes:
1. count the number of words
2. copyright checks?
3. ?
4. upload to google drive.  [[tensaku google account]].  Proofreader could login to Tensaku account on google drive, and access the new file.

Based on the number of words, [[calculate a pre-estimate]] and
[[Notification]] to [[proofreaders]].

need [[Storage]] or Database of:
* [[calculate a pre-estimate]] id
* [[file location]]
* [[words counted]]
* [[client]]'s ownership to file (relationship)
* [[Notification]] messages
  * notification will have link with id specific to this [[calculate a pre-estimate]]

### [[calculate a pre-estimate]] phase

pre-estimate page will show:

* [pre-estimate](calculate a pre-estimate) id
* [[file location]]
* [[words counted]]
* [[client]]'s ownership to file (relationship)
* [[client]]'s previous [estimates](calculate a pre-estimate)
* [[client]]'s previous [sales](sale)
* [[word price]]
* [[extras]]

base estimate is a simple word x word price = amount.

[[extras]] are simple reasons to add to the estimate.

they would contain a public reason, internal reason, and flat cost.

once confirmed upload to gdrive.  send [[Notification]] messages

once ok,  status of [[]] estimate phase - and send estimate.

### [[offer estimate]] phase 

this invoice should be able to be seen from the site or link via email.

[[Payment method]].  Page to show document, invoice, estimate calculation.  - adjust?

paypal.

once [[Payment method]] is complete, again [[contact]] proofreader.

proofreader checks - edited as copy of original in gdrive?

once new copy is done, say complete.

1. any other checks?

notify user of completion.

user can say done or no

if not, [[contact]] [[proofreader]] again.

loop until completion.

Simple calculation page with just word count plus other options:

Time based method - speedy delivery.

Consultation - 5k per 30.

upload calculator - works even for real uploads.