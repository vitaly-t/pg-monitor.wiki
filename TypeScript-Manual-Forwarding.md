If you want to forward events manually in TypeScript, the following approach makes it less error-prone, by making sure that you do not need to know all event parameters, forwarding all of them automatically:

```ts
import {IInitOptions} from 'pg-promise';
import * as monitor from 'pg-monitor';

// helps forward all event parameters automatically:
const forward = (event: monitor.LogEvent, args: IArguments) => (monitor as any)[event].apply(monitor, [...args]);

const options: IInitOptions = {
    connect() {
        forward('connect', arguments);
    },
    disconnect() {
        forward('disconnect', arguments);
    },
    query() {
        forward('query', arguments);
    }
};
```