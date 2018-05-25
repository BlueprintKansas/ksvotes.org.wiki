The UX flow of version 2 differs with three primary changes:

* capture user contact info (name, dob, county, email, phone) on first step
* perform SOS already registered check within the app itself (keep users on our site)
* reduce total time to complete flow

Every input should have a (?) icon next to it that, onclick, answers the question: why are we asking you for this?

## Step 0

Landing page is a form asking for:

* first name (required)
* last name (required)
* DOB (required)
* county (required)
* email (required)
* phone (optional)

If the home page is requested with `?ref=XXXX` GET param, persist that ref code value as a hidden input in the form.

On POST, server writes all those as encrypted blob to both session store (Redis) and persistent store (PostgreSQL). Persistent store should also have UUID, any ref code, and timestamp.

Using name, DOB and county, do the lookup via web scrape of the SOS site. Based on SOS response, present confirmation to the user and either (a) initiate registration flow, or (b) initiate advanced ballot flow. For now, we are concentrating on (a) since that represents v1 functionality.

## Step 0x

This alternate landing page will pre-populate the form via a POST with a `ref=XXXX` code. This allows referring sites to POST us PII and a ref code. It is likely that the referring site will *not* pass us County or DOB, so those fields will not be populated.

From a technical POV, this could be a single landing page, where a `POST https://ksvotes.org/?ref=XXXX` and a `GET https://ksvotes.org/?ref=XXXX` both respond with the same form.

## Step 1

Form with:

* Are you a citizen? checkbox, required
* Will you be at least 18 yo by the next election? checkbox, optional

## Step 2

Form with:

* prefix (dropdown, optional)
* first name (populated, required)
* middle name (optional)
* last name (populated, required)
* suffix (dropdown, optional)
* were you previously registered to vote under a different name? checkbox, toggles a hidden-by-default form asking for same fields, under previous name

## Step 3

Form with:

* Home address (required)
* Apt/Lot (optional)
* City/Town (required)
* State (`KANSAS` hardcoded -- not a dropdown)
* ZIP code (required)
* Previously registered to vote at a different address? checkbox, toggles a hidden-by-default form asking for previous address
* Do you have a separate mailing address? checkbox, toggles a hidden-by-default form asking for mailing address

On submit, server should validate address using the USPS API.

If validation fails, re-render form with a bold red error message and common helpful hints. (TODO: should allow the user to somehow override the validation?)

If validation succeeds, display the normalized address as part of Step 4, but *do not include it on the form image*. Use whatever the user enters on the form itself.

## Step 4

Display validated, normalized address, but with *bold note* indicating it will not be used on the form.

Form with:

* Choice of party (dropdown, required)

## Step 5

Form with:

* Identification

NOTE: we may combine Steps 4 and 5 based on user feedback. The Identification screen may need a wall of text and stand alone.

## Step 6

NVRIS form preview. Important that we cache this image in the session so that user clicks "back" after signing that we can persist the preview. Should invalidate the cache if user clicks "back" to re-enter any information.

Include signing box beneath preview image.

## Step 7

NVRIS signed form preview.

Include County contact information, including email address. We have county already from Step 0.

Include "I affirm that..." checkbox between the signed form preview image.

## Step 8

Confirmation receipt. No form. If we get to (b) advanced ballot feature, then a link to begin that flow.