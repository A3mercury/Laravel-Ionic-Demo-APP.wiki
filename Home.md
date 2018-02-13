# Pre-added Code

### BaseHttpService
```
import { Response } from '@angular/http';

export class BaseHttpService {

    protected parseResponse(response) {
        try {
            return response.json();
        } catch (e) {
            return Promise.reject(response);
        }
    }

    protected handleError(response): Promise<{ body: any, response: any }> {
        let error = {
            body: {},
            response: response
        };
        if (response && response instanceof Response) {
            console.log('BaseHttp - HTTP Response Error:', response);
            try {
                error.body = response.json() || {}
            } catch(e) {}
        } else if (response && response instanceof Error) {
            console.log('BaseHttp - Error Object:', response);
            error.body = response.toString();
        } else if (response) {
            console.log('BaseHttp - Unknown Error:', response);
            try {
                error.body = JSON.stringify(response);
            } catch(e) {}
        }
        return Promise.reject(error);
    }
}
```

# Demo Code

### EnvironmentConstants
```
export const EnvironmentConstants = {
   version: '1.0.0',
   api: 'https://laravel-ionic-demo.dev/',
};
```

### Tasks

tasks.page.ts:
```
@Component({
    selector: 'tasks-page',
    templateUrl: 'tasks.page.html'
})
export class TasksPage {

    tasks: Array<any> = [];

    constructor(
        private navCtrl: NavController,
        private taskSvc: TasksService
    ) {
        this.getTasks();
    }

    private getTasks() {
        this.taskSvc.index()
            .then((response) => {
                this.tasks = response.tasks;
            })
            .catch((err) => {
                console.log(err);
            });
    }

    goToTaskItems(task) {
        this.navCtrl.push(TaskItemsPage, {
            task: task
        });
    }
}
```

tasks.page.html:
```
<ion-header>
    <ion-navbar>
        <ion-title>
            Tasks Page
        </ion-title>
    </ion-navbar>
</ion-header>

<ion-content>
    <ion-list>
        <button ion-item *ngFor="let task of tasks" (click)="goToTaskItems(task)">
            {{ task.title }}
        </button>
    </ion-list>
</ion-content>
```

### Task Items

task-items.page.ts: 
```
@Component({
    selector: 'task-items-page',
    templateUrl: 'task-items.page.html'
})
export class TaskItemsPage {

    task: any;
    items: Array<any> = [];

    constructor(
        private navParams: NavParams,
        private taskSvc: TasksService,
        private taskItemSvc: TaskItemsService,
        private alertCtrl: AlertController
    ) {
        this.task = navParams.get('task');

        this.getTask();
    }

    getTask() {
        this.taskSvc.show(this.task.id)
            .then((response) => {
                this.items = response.items.map((item) => {
                    return {
                        id: item.id,
                        label: item.label,
                        completed: item.completed != null
                    }
                });
                console.log(this.items);
            })
            .catch((err) => {
                console.log(err);
            });
    }

    completeItem(item) {
        this.taskItemSvc.complete({
            item_id: item.id
        })
            .then((response) => {
                console.log(response);
            })
            .catch((err) => {
                console.log(err);
            });
    }

    addItem() {
        let prompt = this.alertCtrl.create({
            title: 'New Task Item',
            message: "Enter a label for your new task item.",
            inputs: [
                {
                    name: 'label',
                    placeholder: 'Label'
                },
            ],
            buttons: [
                {
                    text: 'Cancel',
                    handler: data => {
                        console.log('Cancel clicked');
                    }
                },
                {
                    text: 'Save',
                    handler: data => {
                        this.taskItemSvc.store({
                            task_id: this.task.id,
                            label: data.label,
                        })
                            .then((response) => {
                                this.getTask();
                            })
                            .catch((err) => {
                                console.log(err);
                            });
                    }
                }
            ]
        });
        prompt.present();
    }
}
```

task-items.page.html:
```
<ion-header>
    <ion-navbar>
        <ion-title>
            {{ task.title }}
        </ion-title>
    </ion-navbar>
</ion-header>

<ion-content>
    <ion-list>
        <ion-item *ngFor="let item of items">
            <ion-label>{{ item.label }}</ion-label>
            <ion-checkbox color="dark" (ionChange)="completeItem(item)" [(ngModel)]="item.completed"></ion-checkbox>
        </ion-item>
        <ion-item>
            <button ion-button (click)="addItem()" full large>Add new item</button>
        </ion-item>
    </ion-list>
</ion-content>
```

### Services

tasks.service.ts:
```
@Injectable()
export class TasksService extends BaseHttpService {

    constructor(private http: Http) {
        super();
    }

    index(): Promise<any> {
        return this.http.get(EnvironmentConstants.api + 'tasks')
            .map(this.parseResponse)
            .toPromise();
    }

    show(id: number): Promise<any> {
        return this.http.get(EnvironmentConstants.api + 'task/' + id)
            .map(this.parseResponse)
            .toPromise();
    }
}
```

task-items.service.ts:
```
@Injectable()
export class TaskItemsService extends BaseHttpService {

    constructor(private http: Http) {
        super();
    }

    store(payload: any) {
        return this.http.post(EnvironmentConstants.api + 'task/item/store', payload)
            .map(this.parseResponse)
            .toPromise();
    }

    complete(payload: any) {
        let headers = new Headers();
        headers.append('Content-Type', 'application/json');
        return this.http.post(EnvironmentConstants.api + 'task/item/complete', payload, {
            headers: headers
        })
            .map(this.parseResponse)
            .toPromise();
    }
}
```

### App

app.module.ts:
```
@NgModule({
    declarations: [
        MyApp,
        HomePage,
        TasksPage,
        TaskItemsPage
    ],
    imports: [
        BrowserModule,
        IonicModule.forRoot(MyApp),
        HttpModule
    ],
    bootstrap: [IonicApp],
    entryComponents: [
        MyApp,
        HomePage,
        TasksPage,
        TaskItemsPage
    ],
    providers: [
        StatusBar,
        SplashScreen,
        TasksService,
        TaskItemsService,
        {provide: ErrorHandler, useClass: IonicErrorHandler}
    ]
})
export class AppModule {
}

```
