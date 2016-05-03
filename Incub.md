
##. Infrastructure Transition


Note, for each of the following it isn't necessary to move to foundation infrastructure, but if you aren't a reason should be provided.

* Has the projectname.osgeo.org domain been populated with the projects web presence?
    If not why, and has the project page got a prominent link to the real home? 
    
    There is no URL "mapfish.osgeo.org"
    
    The official URL is mapfish.org and there is a direct link from [[OsGeo]]-website to this site. 

* Is the OSGeo bug tracker being used for the project?
    If not, why? 
    
    No, in the moment trac on the [[MapFish]] site is used. So if migration were a future need, the technical issues should be minimal.     

* Is the OSGeo mailing list manager (http://lists.osgeo.org/) being used for the project?
    If not, why? 
    
    No.

* Is the OSGeo SVN being used for the project?
    If not, why? 
    
    No, but [[MapFish]] does use Subversion [???], so if migration were a future need, the technical issues should be minimal. 

* Are binary and source downloads available from http://download.osgeo.org ?
    If not, why? 
    
    Yes, download and also svn-read access is provided via the [[MapFish]]-Website.
    
    [[MapFish]] packages are distributed through a so-called Python Package
    Index. We don't provide binaries, so we don't think
    http://download.osgeo.org would be appropriate.
        
    

 
##. Community Functioning


* Is there a functioning user support mechanisms (ie. mailing list)?
    indicate the available user support mechanisms, and whether they seem to be functioning well (are getting used and get answers). 
    
    There are two mailing-lists:
    [[[MapFish]]-Users] 259 members
    [[[MapFish]]-Dev] 103 members

    
    There is a good operation on this list with a really fast response time. 
    

* Are source and binary downloads for the package available?
    yes/no (and any caveats) 
    
    Yes, both the sources and binaries are distributed.
    For installation there is an installation script for download which makes install really easy to everybody.
    There are also links for direct SVN-checkout and manuals for installing from source.

    
    There are also brief manuals for installing the environment, getting [[MapFish]] running with Apache and so on.

* Has a Project Steering Committee been formed, and given control of the project?
    yes/no, indicate members and whether it has effective control. 
    
    Yes, the PSC was formed in 2009. There are 7 members, 5 were voted by the community and 2 were voted by the PSC afterwards.
    Members are:
    Eric Lemoine (Chair)
    Bruno Binet
    Yves Moisan
    Julien-Samuel Lacroix
    Till Adams
    David Oesch
    Cedric Moullet
    
    

* Does the Project Steering Committee have documentation on project procedures for PSC decisions, contributor guidelines, etc.
    yes/no - provide pointers to various related documents. 
    
    Yes. There is a "MapFish Project Steering Committee Process" outlined on the wiki (http://trac.mapfish.org/trac/mapfish/wiki/Community/PSC/Process).
    In general the process is derivated from the [[OsGeo]] Projects [[OpenLayers]], GDAL and Mapserver.
    

* How many active developers are there? Are they from multiple organizations?
    Indicate number and some organizations involved. 
    
    There are about 5 active developers, all from Camptocamp.
    


##. Foundation Membership


* Have project documents been updated to reflect membership in the foundation, and the relationship of the project to the foundation?
    If not, indicate when this will occur. 
    
    [should be our priority. As I said I can work on that.](Eric:This)
    

* Has an effort been made to brand the project web site with OSGeo foundation web styling and branding marks?
    If not, indicate what is planned. (note: currently an OSGeo web style has not bee established) 
    
    Not yet. We will wait for an OSGeo web style to be established before using this style.
    [I googled around to find any information about this style, I do not know the exact status, but as it is still in the template, I guess
    this is still the status]
    


##. Code Copyright Review


* Has a Code Provenance Review document been prepared for the project?
    yes/no - point to review document. 

   [Mail from Gary:Till,

   The provenance review document for QGIS incubation can be viewed here:

   [https://trac.osgeo.org/qgis/browser/trunk/qgis/PROVENANCE]

   The review consisted of manually looking at each source file and
   checking for potential copyright problems and ensuring a
   copyright/license comment was at the head of each file. In addition, the
   libraries used were documented to make sure all was in line with the
   open source license.]


* Have issues raised in the provenance review been adequately addressed?
    indicate outstanding issues. 

* Are Commiter Responsibilities Guidelines covering legal issues in place?
    yes/no - point to the guidelines and indicate if it is adopted by PSC, and accepted by all commiters. 
    
    [In general these are quiestions which are straight to the developers. I think, if there are no activities
    in this direction, we should start them. I think the number of developers is still short, so its probably easy
    to do this now. I've contact people from the QGIS and asked how they did this.
    Here are some links on other project's documents:
    http://wiki.osgeo.org/wiki/MapServer_Provenance_Review
    http://wiki.osgeo.org/wiki/OpenLayers_Provenance_Review
    
    and here is a rather old doc on [[OsGeo]]-page on this:
    http://www.osgeo.org/incubator/process/codereview.html
    ]
    
    