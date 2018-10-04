# **Concurrency Model of Git Storage**

Knowledge Engine's user knowledge are stored as plain text files (currently in the format of YAML). We also use git to manage its versioning. Currently we use Elasticsearch for the query. This document is to explore a potential concurrency model to top of git for accessing and modifying the git repos storing these files.

Normally for Knowledge Engine, because each user has his/her own repo, there isn't much issue of concurrent write. However, we here want to have an exploration of possible concurrency model built on top of git, which might be useful in the future (for example, the shared marketplace data).


### **Git Concurrency Model**

Use git commit as one level of isolation. If commit not successful, automatically nothing happens.

Git itself's concurrency is pretty good, as it always just add new data, and only lock one number.

The main issue might be how to merge in the case of conflict. The app should be able to write the logic to handle the merging in various cases, and git storage should provide the interface to help the app writing the logic.


### **Isolation level**

If only at file level isolation, will it be sufficient?

Whether higher or lower level isolation levels are needed? For example, lock on a folder such as all snippets, or all tags?

Git should be ok with concurrent read and write (actually writing new data) on file level.

What if multiple threads are writing new commit to the same file? The one that got committed later will just fail.


### **MVCC**


### **Query with Elasticsearch**


### **Local Repos**

Server can store the git repo locally and only periodically push to gitlab server. This is an alternative approach other than using gitlab rest api directly to write and read data.


### **With Gitlab**

Git's concurrency? also GgitLlab's concurrency?

Gitlab should be stateless? If so, no concurrency issue. Just how fast it handles concurrent requests. If gitlab is fronted with nginx, how it handles the requests passed over by nginx?


### **Referencing previous document**



*   **transaction can be implemented using git commit**. For the bare repository on the server, even rollback is not needed if a git commit is not successful. By default, every data operation is wrapped around in a transaction (e.g. git commit). But transaction can also be used across several operations
*   since git only adds new hashed object to the repository, there is no issue of concurrent threads modifying the same data. The only place that will have competition for data is when modifying the ref with SHA1 hash, which git deals with using file lock. The ref file is very small, and thus modifying it is very quick. So git has little concurrency issue when it comes to data
*   with git, it is simple and straightforward to implement [snapshot isolation](https://en.wikipedia.org/wiki/Snapshot_isolation) in concurrency control. For write skew anomaly that can still happen with snapshot isolation, the transaction should be applied by the application level by the application developer to prevent such data anomaly
*   however, whether it can process high volume of concurrent requests is another issue. For example, when fronted with gitlab, whether gitlab processes requests in blocking or non-blocking way can affect the performance significantly, which needs to be investigated. Git packing can be configured to speed up performance as well.
*   using git with plain text files as data storage, since there is no indexing mechanism, ES or sqlite can be used for that purpose. For CRUD operations, reading can be done (exclusively) on ES, C,U,D have to change the git repo first. Webhook can be used to update the ES after changing git repo. Currently no transaction to wrap git modification together with es modification. When ES is not available, it falls back on sqlite (Not to implement in the current stage).
*   since some data can be private, such as SE, the repo should be private repo. Other people can only view the repo through our app instead of viewing the git rep directly