# Guide Style People Management
This document presents the syntax, conventions, and structure of the components. The purpose is to maintain a convention line to maintain the same line of code writing. \
We follow the angular style guides: https://angular.io/guide/styleguide
## General Naming Guidelines
1. Consider creating a folder for a component when it has multiple accompanying files (.ts, .html, .css and .spec). e.g.
```bash 
add-challenge.component.ts 
add-challenge.component.spect.ts
add-challenge.component.html
add-challenge.component.
```
2. Use consistent names for all symbols. Names of folders and files should clearly convey their intent. For example, app/candidate/candidates-list.component.ts may contain a component that manages a list of heroes.
3. Use dashes to separate words in the descriptive name. For example, add-challenge.component.ts
4. Use consistent names for all assets named after what they represent. 

| Symbol Name | File Name |
| -------------------------- | ---------------- |
|@Component({ ... })  export class AppComponent { }| app.component.ts |

5. Use consistent names for all services named after their features.

| Symbol Name | File Name |
| -------------------------- | ---------------- |
|@Injectable() export class ChallengeWorkFlowService { }| challenge-workflow.service.ts |

6. Name test specification files the same as the component they test.0
7. Name test specification files with a suffix of .spec. For example, add-interview.component.spec.ts 
8. Name end-to-end test specification files after the feature they test with a suffix of .e2e-spec.
9. Extract templates and styles into a separate file.
10. Use the @Input() and @Output() class decorators instead of the inputs and outputs properties of the @Directive and @Component metadata: Consider placing @Input() or @Output() on the same line as the property it decorates.
```Bash
export class DataTableComponent {
 @Input('rowItems') rowItems: ResponseList = { content: [], totalCount: 0 };
 @Input('rowSettings') rowSettings: RowSetting[] = [];
 @Input('showFilter') showFilter: boolean = false;
 @Input('showPagination') showPagination: boolean = false;
 @Input('filteringFields') filteringFields: Object;
 @Output('getAllData') getAllData = new EventEmitter();
 @Input('itemsPerPage') itemsPerPage: number = 5;
 totalItems: any;
 page: any = 1;
}
```
11. Limit logic in a component to only that required for the view. All other logic should be delegated to services. Move reusable logic to services and keep components simple and focused on their intended purpose.
12. Create services with a single responsibility that is encapsulated by its context. Create a new service once the service begins to exceed that singular purpose.
13. Use the @Injectable() class decorator instead of the @Inject parameter decorator when using types as tokens for the dependencies of a service.
```Bash
@Injectable({
 providedIn: 'root'
})
export class CandidateService {}
```







