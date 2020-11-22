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

Operator: les operateurs sont les map et les filtres qui peuvent être utilisés pour manipuler les données observées avant leur traitement.