Welcome to the angular-the-complete-guide wiki!
### Observable
Observable  est une technique utilisé pour communiquer entre différent partie d'une application de façon asynchrone et la gestion des évènements.

Exemple:

```
import {interval, Observable, Subscribable, Subscription} from 'rxjs';
...
interval(1000).subscribe(counter => {
      console.log(counter);
});
```

On peut aussi créer des Observable custom.
```
    const customIntervalObserver = new Observable((observer) => {
      let count = 0;
      setInterval(() => {
        observer.next(count);
        if (count === 3) {
          observer.error(new Error('Observer error: count is equals to 3!'));
        }
        if (count === 4) {
          // this will never happen in this case as counter throw an error when it is 3
          observer.complete();
        }
        count++;
      }, 1100);
    });

    this.secondObsSubscription = customIntervalObserver.subscribe(count => {
      console.log('second obs: ' + count);
    }, error => {
    console.log(error);
    alert(error.message);
    }, () => {
      console.log('observer completed!');
    });
```
Operator: les operateurs sont les map et les filtres qui peuvent être utilisés pour manipuler les données observées avant leur traitement.

    customIntervalObserver.pipe(
      filter( data => {
        return data > 0; // filter  positive numbers
      }),
      map((data: number) => {
      return 'Rounded ' + (data + 1); // add one to the current number
    }))
    .subscribe(count => {
      console.log('second obs: ' + count);
    }, error => {
    console.log(error);
    alert(error.message);
    }, () => {
      console.log('observer completed!');
    });

Use subject instead of EventEmiter but not when you are using @Output. Subject is a better EventEmitter

Just-In-Time vs Ahead-Of-Time Compilation
With the JIT (Just-In-Time) the compilation is done in the browser. It is possible to see angular source code in the browser while you are debugging. But the is heavy for the final application size and the compilation time can be longer if the application is larger.
With AOT (Ahead-Of-Time) the compilation, convert typescript to javascript, is done before it is sent to the browser. The final size is small.
JIT is done with: ng serve
AOT is done with: ng build --prod

###NgRx
manage complex application state in large application.