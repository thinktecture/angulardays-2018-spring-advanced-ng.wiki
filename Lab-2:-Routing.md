# 1. Update repository

On your command line, perform the following steps:

```bash
$ git reset --hard
$ git pull
```

# 2. Lab

The speaker was so kind and introduced routing and a new component for you. Make sure to check out the app.routes.ts file. This component will show details to a Star Wars character based on its ID of the [Star Wars API](https://swapi.co/). The route for this new component is parameterized. The `ActivatedRoute` injected in the `StarwarsComponent`’s constructor will give you the ability to update the component based on a change of the route parameter, without re-instantiating it.

- [x] Subscribe to parameter changes of the `id` parameter. Refer to the [Angular Router tutorial](https://angular.io/tutorial/toh-pt5#routable-herodetailcomponent) if necessary.
- [x] Call the SWAPI using Angular’s `HttpClient`. Refer to [its documentation](https://angular.io/guide/http#getting-json-data) if necessary.
- [x] Make use of RxJS’s `switchMap` operator in order to cancel the in-flight network request in case the Route is updated or left. Refer to [this tutorial](https://www.learnrxjs.io/operators/transformation/switchmap.html) if necessary.

<details>
<summary><strong>Bonus</strong></summary>

- [x] Bind more details of the Star Wars character in the view of the component.
- [x] Handle the error
- [x] Show a loading animation.

</details>