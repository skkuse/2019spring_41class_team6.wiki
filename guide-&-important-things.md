# Dillinger
### git guide

This is written on the basis of CLI.
If you use GUI, you only need to refer to the order and options.

##### lint
```sh
$ npm run lint
```

##### add
```sh
$ git add -p
```
##### commit
```sh
$ git commit -m “[COMMIT MESSAGE]”
```
or
```sh
$ git commit -s
```
(commit with prompt)

##### pull
```sh
$ git pull origin master —rebase
```
To prevent 3-way Merge, you must use the rebase option
##### push
```sh
git push origin master
```

##### extra
```sh
git diff
git reset
git show
git commit —amend
```

### export component form example
Default code to be included in each vue file
These codes must be in the <script> tag in the vue file
```javascript
export default {
    name: "name of component",
    data: () => {
        return {
            data1: null,
            data2: null
        }
    },
    methods: {
        sampleFunction1: function() {
            console.log("sample1")
        },
        sampleFunction2: function() {
            alert("sample2")
        }
    }
}
```

### db guide

to use database, you should import object from 'firebase.js'

##### import
```javascript
import { db } from '@/firebase.js'
```

##### get all data in collection from firestore
```javascript
db.collection("[COLLECTION NAME]")
    .get()
    .then(function(querySnapshot) {
        querySnapshot.forEach(function(doc) {
            console.log(doc.id, " => ", doc.data());
        });
    })
    .catch(function(error) {
        console.log("Error getting documents: ", error);
    });
```

##### add data to firestore
```javascript
db.collection("[COLLECTION NAME]")
    .add({
        key1: value1,
        key2: value2,
        createdAt: +new Date()
    })
    .then(() => {
        console.log("success")
    })
    .catch(error => {
        console.log("error occured:", error)
    })
```




