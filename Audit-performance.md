# Audit performance

## The competitor
Following the competitor's webpage, [todolistme.net](http://todolistme.net/) which was examined too. In addition to todo-list-app it contains the following functionalities:

* Subpages with instructions
* contact information and development options
* Registration
* Synchronizing with accounts
* Printing
* Commercials
* Multiple lists
* Sorting
* Drag and drop reordering

As the two apps differ a lot and todolistme is a more developed solution only basic comparison was analyzed. Below are the results of the basic audit for todolistme.

### Loading "todolistme"

* Requests: 108
* Transferred: 1.1 MB
* Transfer time: 14.25s
* DOM loads: 3.45s
* Page loads in: 10.66s
* Resources: 3.0 MB

## Loading analysis results are available below:
These technical data was collected from the DevTools tool in Chrome, as well as the [gtmetrix.com](https://gtmetrix.com/) and dareboost sites.
### Competitor's audit

<img src="https://github.com/FotieMConstant/Todo-list-app/blob/master/screenshot/competitorNetwork.PNG" alt="drawing" width="500"/>

<img src="https://github.com/FotieMConstant/Todo-list-app/blob/master/screenshot/competitorPerformance.PNG" alt="drawing" width="500"/>

### Our App's audit
Due to the fact that I used gulp plugins to optimize downloads of javascript and CSS files to minimize, concatenate, and optimize production code, I have a relatively performant app compacted to our competitor.
<img src="https://github.com/FotieMConstant/Todo-list-app/blob/master/screenshot/fileload.PNG" alt="drawing" width="500"/>

<img src="https://github.com/FotieMConstant/Todo-list-app/blob/master/screenshot/Performance.PNG" alt="drawing" width="500"/>


## Comparison of our application with that of the competitor
A comparison between the competitor and our application

```sh
                todolistme    todo-list-app
               
Requests:	108	          15
Transferred:	1.1 MB	          5.6 kb
DOM loads:	3.45 s	          734 ms
Page loads in:	10.66 s	          2.76 s
Resources:      3.0 MB            47.6 kb
```

## Benchmark data






## Summary
**todolistme**
_**Pros (+)**_

* Clean Design
* A lot of useful functionalities - App has more functionalities than our app
* Number of well-optimized images for better user experience and well-optimized CSS
* Well supported

_**Cons (-)**_

* Loading time - Takes a lot of time to load
* Memory consumption - consumes a lot of memory compared to our app
* Overall performance strongly influenced by internal JavaScript
* Ads that delays loading and increases data transfer

**todo-list-app**
_**Pros (+)**_

* Fast loading and operating
* Low memory consumption
* Low data transfer
* Good coding practices, based on the MVC model easy to understand and develop
* Minimalistic design

_**Cons (-)**_

* Limited functionality