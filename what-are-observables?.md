![](https://github.com/nikhilbang44/angular_2-4_demo/blob/master/2)
* You can think of an observable as an array whose items arrive asynchronously over time. Observables help you manage asynchronous data, such as data coming from a backend service. Observables are used within Angular itself, including Angular’s event system and its http client service. To use observables, Angular uses a third-party library called Reactive Extensions (RxJS). Observables are a proposed feature for ES 2016, the next version of JavaScript.
*  The Observable isn’t an Angular specific feature, but a new standard for managing async data that will be included in the ES7 release. Angular uses observables extensively in the event system and the HTTP service.
* Observables are lazy collections of multiple values over time.<br>
    **Observables are lazy**<br>
             You could think of lazy observables as newsletters. For each subscriber, a new newsletter is created. They are then only sent to those people, and not to anyone else.<br>
      **Observables can have multiple values over time**<br>
             Now if you keep that subscription to the newsletter open, you will get a new one every once and a while. The sender decides when you get it but all you have to do is just wait until it comes straight into your inbox.



# [ Observables, Observers and Operators Introduction](https://toddmotto.com/rxjs-observables-observers-operators)