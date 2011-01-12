# Requirements

## Terminology

* member - someone who has registered with the WEHub site.
* user - someone who may be anonymous (not registered) or a registered memeber
* group - a set of members
* group owner - the owner of a group is the member who created it.
* data source - an entity in the WEHub that represents the source of data imported into the system.
* data owner - the entity that owns a data set in the WEHub. This could be a member or a data source. 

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
                 * observed property categories (eg water quality, water quantity) - TBD
                     * observed properties (eg dissolved oxygen) 
             * base data
                 * feature datasets 
             * date range
             * keyword 

        2. The WEHub will provide a simple search interface using a subset of the parameters in #2.1.1.
Likely, only keyword search.
        3. The WEHub will provide an advanced search interface using all the search parameters in #2.1.1.

    2. Members will be able to perform a spatial search using a bounding box or point search.
        1. Members will be able to filter the spatial search by the following parameters:
            * source (member's data, shared data, public system data sets)
            * observation data
                * observed property categories (eg water quality, water quantity) - TBD
                    * observed properties 
            * base data
                * feature datasets 
            * date range
            * keyword 

        2. The WEHub will provide a simple spatial search interface using a subset of the parameters in #2.2.1.
Likely, one click map search.
        3. The WEHub will provide an advanced spatial search interface using all the search parameters in #2.2.1 and bounding box search capability.

    3. Members will be presented with a list of data sets matching the submitted search criteria.
        1. For each data set in the search results the following data will be displayed:
            * contextual meta-data (description, dates, source, etc)
            * number of features in the data set
            * number of observations in the data set
            * observed properties in the data set 

    4. Members will be able to select one or more data sets which they can then view (see #4.1) or download (see #5.1).
    5. Members will be able to clear the current search and begin a new search.
    6. Members will be able to bookmark data sets for later use (i.e. "My Data Sets").

3. ## Member Contributed Data Set Requirements
    1. Members will be able to upload data sets to the WEHub site.
        1. The member who uploads a data set becomes the data owner of the data set.
    2. Members will be able to upload the following data file types to the WEHub site
        * Shape
        * KML
        * Excel
        * CSV 
        1. The WEHub system should be flexible enough to support other data file types in the future.
        2. The WEHub system should be flexible enough to have web services (WMS) contributed to the site by members.
    3. When uploading a data set, members will be able to associate the following metadata with the data set:
        * contributor name
        * at least one of email or contact number
        * title
        * description (optional)
        * dates (optional)
        * observed property category or base data? (optional)
        * generic tags (optional) 
        1. Where available, data set metadata will be pre-populated with the uploading member's account data.
        2. The WEHub should be flexible enough to support upload of a standard structured meta-data file in the future.
        3. The WEHub may attempt to associate system data keys with the data columns in the uploaded file.
        4. If the WEHub is unable to associate all data columns in the uploaded file with system data keys, the uploading member will be able to manual associate the data. See #3.6.
    4. When uploading a data file, members will be able to specify who may access the data file.
        1. By default, the uploaded data set will only be visible to the uploader.
        2. Members may allow access to the uploaded data set to any of the groups they are a part of.
        3. Members may allow public access to the uploaded data set.
        4. Members will be notified of new data uploads from other members in the groups they belong to (including the 'friends' list), depending on the access selected by the uploader.
    5. Each data set uploaded by a member (see #3.1) will have a unique page on the WEHub site.
        1. Any member with access to a data set (as determined by the data owner in #3.4) will have access to the data set's WEHub page.
    6. TODO: System key association
    7. Members will be able to add a comment for a data set they have access to on the data set's WEHub page.
        1. Members will be able to reply to comments previously added on a data set's WEHub page.
        2. Members will have the option of receiving email notification when comments are added to a data set's WEHub page.
    8. Members will be able to rate (on a scale/mechanism to be determined) a data set they have access to on the data set's WEHub page.
        1. The aggregated member ratings for a data set will be displayed on the data set's WEHub page.
    9. Members will be able to delete data sets that they own.
    10. Members will be able to upload new data files for data sets that they own.


4. ## Member Page Requirements
    1. Each member will have a private "home" page on the WEHub site.
    2. The following data will be displayed on the each member's WEHub page.
        * Notification of access to new data sets added to the WEHub system (see #3.4.4).
        * Notification of comments added to a data set's page for data set's the member has access to and which the member has chosen to receive comment notification for. (see #3.7.1)
        * List of friends and groups the member belongs to (see #1.5)
        * List of data sets the member has bookmarked for later use. (see #2.8)
        * List of owned data sets and links to data set manipulation functionality (see #3._Member_Contributed_Data_Set_Requirements). 


5. ## Data Export Requirements
    1. Members will be able to export data sets which they have access to.
        2. The WEHub will support exporting data in the following formats:
            * Excel
            * CSV
            * Shape
            * KML 

6. ## Data Translation Requirements
    1. The WEHub system must be able to import the following data file types into the system.
        * WMS
        * WFS
        * KML/KMZ
        * SHP
        * GeoRSS
        * GeoJSON
        * SOS
        * XML
        * JSON
        * RSS
        * Excel
        * CSV
        * WaterML
        * GroundWaterML 

    2. The WEHub system must be able to translate from GeoJSON to the formats specified for export in #5.2.

7. ## Data Viewing Requirements 