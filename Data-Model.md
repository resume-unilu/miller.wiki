Miller data model is quite straightforward.
They makes use of django defautl models for `user` and `group` so that authentification mechanism can be extended painlessly. 
Everything related to a piece of writing is mapped to a **Story**, being either a scientific article or a blog news. A story can point to one or more stories (namely **voc**) or to external resources (namely *doc*, mapped via the **Document** model).

**Authors** are treated separately from the platform users: one user can have multiple identities and authors can be detached from users. This way, we do not have to care about *unsubscriptions* or user unrelated authors. Story can have **followers** (users following the instance, thanks to the django-action-stream module) and **comments**.

Finally, every static page is mapped to a **Page** model.

All models have their api endpoints, served via the standard REST mechanism `/api/<model_name>` (this works for the static pages as well)

### hands on
Each model is located inside `miller/models/<model_name>.py`, its REST api modelviewset class is inside `miller/api/<model_name>.py` and class related serializers for the REST api are defined in `miller/api/serializers.py`. There is more than one serializer per model: one for the list, one for the single item and optionally one for the instance creation (for POST/PATCH requests on the REST api).

##story
Story maps everything related to a piece of writing. Each story has a **markdown** representation in the form of a versioned `.md` file, that is, this file is stored in a gitted folder: behind the scenes, any time a story is saved, a `git commit` is performed. The git folder *parent* path should be set during installation process using the `settings.GIT_ROOT` variable in `local_settings.py` file - default value: `./contents`. Below this root path, every user has its own folder where his stories as **owner** are stored.
Some features below:

1. Only the staff, the owner and co-authors can edit a story via the api endpoint.

1. stories are *multilingual*

   The `story.metadata` field is a JSON field which contains the translations for the **title** and the **abstract**. The translations for the story contents are given via the comment tag `lang`:
   
   ``` markdown
   <!-- lang:fr_FR -->
   *French* content below
   ...
   <!-- lang:en_GB -->
   __English__ content below
   ...
   ```
2. modification on a story save an *action* (see django-action-stream library for more info) and users can follow  Optionally, a websocket is also available through django-channel.

3. Connections with other stories (aka **VOC** and documents aka **DOC**) are done via a simple **relative markdown link** which specify the type of content, `voc` or `doc` followed by the instance `slug`



##tags
A story can have one or more tags. Tag can be publishable or for internal use. There are **predefined categories** that define the usage in the platform:

1. category: **writing**

It may contain a number of *publications* different than blog post or news: `paper:writing` or `glossary:writing` are the default ones but feel free to add your own. 

BEWARE! we use the special **collection** tag to tag a story as collection. Note that collections (story tagged with collection tag) have their own *REST api* endpoint because they need to load other stories details!

2. category: **blog**
To differentiate stories dedicated to events (`event:writing`) and news (`news:writing`)


3. category: **keyword**
Free tags for your stories should be put here

Feel free to add as many other categories you need, e.g. for a specific glossary.

