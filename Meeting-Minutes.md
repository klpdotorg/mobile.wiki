## 11 May 2016 - Login and Userflows 

Attendees: Ashok, Haris, Subha, Vinayak, Megha

#### Discussions
* From the mobile device: No Authentication between FC and TC devices. Their respective apps talk via their devices.
Data will contain the username/id / phone number.
* From the mobile device: Can the FC directly sync with the Server? If yes, then we have to make sure there's no duplication i.e., data synced from FC and TC device.
* From the mobile device: Taluk coordinator also authenticates with a pin and mobile number with the server and can sync aggregated FC data to the server.
* From the Server: Default set of data points come back to the Taluk Coordinator, he should also be allowed to make choice. The data that comes back to the Taluk coordinator is the aggregated value (E.g: % age of schools with drinking water) for every heirarchy above school (cluster, block, district, ward/ gp, MLA Constituency, MP Consituency)

#### Deliverables
* Ashok to introduce Haris to Jagadish
* Haris to talk to Jagadish for Bluetooth stack.
* Haris ask Jagadish about the -Lakhon mein Ek- for Pratham.
* Call today at 3 pm to discuss DB schema.

----

## 9 May 2016 - DB Schema and API Spec

Attendees: Haris, Subha, Vinayak, Megha

#### Discussions
* Api Spec for dubdubdub server is here:
https://github.com/klpdotorg/dubdubdub/wiki/Community-Mobile-App-API-Spec
* Legacy Schema for the stories related tables are ![here to view](https://drive.google.com/file/d/0B7r0lQCCQw8vWkhwREIxUWpQZVJ2S2prd3ZLT09MSXc4a0V3/view?usp=sharing).

#### Deliverables
* Haris will describe Authentication flow to Ashok as discussed on the call in a separate mail. We need to have an understanding of what is viable in terms of communicating auth information to field coordinators.  Ashok, needs to help take a call.
* Haris will evaluate User table and see if has everything we need for Auth
* DB schema is as seen in this diagram. We may introduce a new model called Surveys that has the meta data for a survey wrapped around a question group id. 
* DB Schema on the local store can be very similar to schema on the server. Subha, Bibhas, Vinayak: please check schema and comment on 3 & 4
* ALL:  please check API definition and see if anything is missing apart from the Authentication flow.

----

## 5 May 2016 - Ionic vs. Native

Attendees: Bibhas, Haris, Subha, Akshay, Megha

#### Discussions
* the Ionic vs. Native debate is past us. Though ionic as a framework can help us with quick development and is cross-platform, Bibhas's learning is that it depends on third party plugins and compatibility and version issues may creep up on us. Bibhas' demo is here: https://creator.ionic.io/share/367bd7b5e0d6
We will build a native android app.
* Akshay has offered help from android developer friends to assess compliance/ quality of set up as we move forward. Haris has friends too. This seems to be the Bangalore Droid developer mailing list.
http://www.meetup.com/blrdroid/messages/archive/
* Turns out Subha had partially written an Android app before she quit IBM and we have hidden (more like silent) talent in Deviprasad, whom we might loop in at a later point.
* Megha needs to understand Design for Android apps : http://developer.android.com/design/index.html


#### Deliverables
* Bibhas, Subha and Megha to look at Haris' milestone document here and see if anything needs to be further detailed.
https://docs.google.com/document/d/1lqhcBt9sIdKGzZHvE6topaVywCpzRCpqPFDFI7YryGU/edit?usp=sharing
* Haris will check in basic structure of the app into github today. 
* Haris by Monday he will add survey and question screens. 
* Ashok needs to come up with a name for this app. Preferably a 2/3 syllable Kannada name?
* There will be a call / meeting on each milestone date in the document:
https://docs.google.com/document/d/1lqhcBt9sIdKGzZHvE6topaVywCpzRCpqPFDFI7YryGU/edit?usp=sharing
