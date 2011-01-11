# Terminology

* member - someone who has registered an account with the WEHub site.
* group - a set of members
* group owner - the owner of a group is the member who created it.
* data source - an entity in the WEHub that represents the source of data imported into the system.
* data owner - the entity that owns a data set in the WEHub. This could be a member or a data source. 

# Requirements

1. ## Account Management Requirements
    1. People must be able to register as a member of the WEHub site.
        1. The following data will be required for registration:
            * handle (username)
            * email address
            * password (with confirmation)
            * first name
            * last name
            * university
            * url
            * others 
        2. A member's email addresses must be confirmed before registration can be completed.
    2. A member will be able to change their password.
    3. A member will be able to request a password reset.
    4. The WEHub will support group administration.
    5.
        1. A member will be able to create groups. The member who creates the group is the group owner.
            1. Each group will have the following meta-data associated with it:
                * creator
                * name
                * description
                * creation date 
        2. A member will be able to view all groups in the system.
        3. A member will be able to request access to a group.
            1. When a member requests access to a group, the owner of the group will be notified of the access request.
        4. Group owners will be able to approve or deny group access to a group.
        5. Group owners will be able to invite members to join the owned group. They obviously must have a priori knowledge of the member (via email address).
        6. Each member will be able to administer a private list of associated WEHub members. (i.e. 'friends').
            1. Members will be able to request the addition of another member to their associate list.
                1. When a member requests that another member be added to their associate list, the member being added will be notified of the request.
            2. Members will be able to approve or deny their addition to another member's associate list.
            3. Approval of a member's participation in another member's associate list, will automatically include the other's member in the approving member's associate list.
            4. Members will be able to remove entries from their associate list.


2. ## Catalog Search Requirements
    1. Members will be able to search the data catalogue.
        1. Members will be able to perform a search of the data catalogue using the following parameters:
             * source (member's data, shared data, public system data sets)
             * region
             * watershed
             * station
             * observation data
                 o observed property categories (eg water quality, water quantity) - TBD
                        + observed properties (eg dissolved oxygen) 
             * base data
                  o feature datasets 
             * date range
             * keyword 

2.1.2: The WEHub will provide a simple search interface using a subset of the parameters in #2.1.1.
Likely, only keyword search.
2.1.3: The WEHub will provide an advanced search interface using all the search parameters in #2.1.1.
2.2: Members will be able to perform a spatial search using a bounding box or point search.
2.2.1: Members will be able to filter the spatial search by the following parameters:

    * source (member's data, shared data, public system data sets)
    * observation data
          o observed property categories (eg water quality, water quantity) - TBD
                + observed properties 
    * base data
          o feature datasets 
    * date range
    * keyword 

2.2.2: The WEHub will provide a simple spatial search interface using a subset of the parameters in #2.2.1.
Likely, one click map search.
2.2.3: The WEHub will provide an advanced spatial search interface using all the search parameters in #2.2.1 and bounding box search capability.


2.3: Members will be presented with a list of data sets matching the submitted search criteria.
2.3.1: For each data set in the search results the following data will be displayed:

    * contextual meta-data (description, dates, source, etc)
    * number of features in the data set
    * number of observations in the data set
    * observed properties in the data set 

2.4: Members will be able to select one or more data sets which they can then view (see #4.1) or download (see #5.1).
2.5: Members will be able to clear the current search and begin a new search.
2.6: Members will be able to bookmark data sets for later use (i.e. "My Data Sets").



[edit] 3. Member Contributed Data Set Requirements
3.1: Members will be able to upload data sets to the WEHub site.
3.1.1: The member who uploads a data set becomes the data owner of the data set.
3.2: Members will be able to upload the following data file types to the WEHub site

    * Shape
    * KML
    * Excel
    * CSV 

3.2.1: The WEHub system should be flexible enough to support other data file types in the future.
3.2.2: The WEHub system should be flexible enough to have web services (WMS) contributed to the site by members.
3.3: When uploading a data set, members will be able to associate the following metadata with the data set:

    * contributor name
    * at least one of email or contact number
    * title
    * description (optional)
    * dates (optional)
    * observed property category or base data? (optional)
    * generic tags (optional) 

3.3.1: Where available, data set metadata will be pre-populated with the uploading member's account data.
3.3.2: The WEHub should be flexible enough to support upload of a standard structured meta-data file in the future.
3.3.3: The WEHub may attempt to associate system data keys with the data columns in the uploaded file.
3.3.4: If the WEHub is unable to associate all data columns in the uploaded file with system data keys, the uploading member will be able to manual associate the data. See #3.6.
3.4: When uploading a data file, members will be able to specify who may ac