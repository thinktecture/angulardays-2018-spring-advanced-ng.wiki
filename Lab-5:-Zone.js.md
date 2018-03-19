# 1. Update repository

On your command line, perform the following steps:

```bash
$ git reset --hard
$ git pull
```

# 2. Lab

The speaker added new components. Take a look at the `BoxComponent` and see how slow it’s running in the browser.
Let’s make it fast: Replace all `HostBindings` and `HostListeners` by calls to the [`Renderer2`](https://angular.io/api/core/Renderer2) using the component’s [`ElementRef`](https://angular.io/api/core/ElementRef). Make sure to run all calls related to moving the box outside of Angular’s zone. You may refer to [this blog article](https://christianliebel.com/2016/11/angular-2-protractor-timeout-heres-fix/).