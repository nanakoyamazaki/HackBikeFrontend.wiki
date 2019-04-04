Welcome to the HackBikeFrontend wiki!

0. setup

    - [nodebrew](https://github.com/hokaccha/nodebrew)
        - install latest node and npm
    - [angular cli](https://cli.angular.io)
    - [code](https://code.visualstudio.com)
    - git clone ```https://github.com/yamazakinanako/HackBikeFrontend```

1. make an angular app

```ng new app_name —-skip-git```

```cd app_name```

```ng serve```

2. push to git

[git how to](http://fab.cba.mit.edu/classes/4.140/EECS/people/bzy/Git_tutorial_-_MAS.863.18.pdf)

- fundamentals
`git add`, `git commit`, `git push`, `git pull`

- other git commands
`git status`, `git log`, `git branch`, `git rebase` `git checkout`, `git checkout -b`

ここまで
***

3. make a component 

3-1. manual creation

directory structure

```
app/test/test.component.ts
     test.component.html
```

test.component.ts

```
import { Component } from ‘@angular/core’

@Component({
  selector: ‘app-test’,
  templateUrls: [‘./test.component.html’]
})
export class TestComponent {}
```

test.component.html

what ever

app.module.ts

```
import { TestComponent } from ‘./test/test.component.ts’
```

```
declarations: [
‘AppComponent’,
‘TestComponent’
]
```

app.component.html

```
<app-test></app-test>
```

3-2. auto

```
ng generate component test2
```

4. make a service
    - fetch data from [cityio](https://github.com/CityScope/CS_CityIO_Backend)

5. import mapbox, use it

```npm i mapbox-gl —save```