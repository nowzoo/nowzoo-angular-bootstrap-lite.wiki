- `NzbTooltipDirective` [code](https://github.com/nowzoo/nowzoo-angular-bootstrap-lite/blob/master/src/tooltip/nzb-tooltip.directive.ts)
- `selector: '[nzbTooltip]'`
- `exportAs: 'nzbTooltip'`
- [Examples](https://nowzoo.github.io/nowzoo-angular-bootstrap-lite/tooltips)

## Usage

Simple: use the `title`(or `data-title`) attribute to set the title.
```html
<button class="btn btn-primary"
  nzbTooltip
  #tooltipInstance="nzbTooltip"
  title="Static Title">Tooltip</button>
```
Fancier: use `nzbTooltipTitle` with `ng-template` to interpolate variables
```html
<button class="btn btn-primary"
  nzbTooltip
  #tooltipInstance="nzbTooltip"
  [nzbTooltipTitle]="tooltipTitle">Tooltip</button>
<ng-template #tooltipTitle>
  Shown for {{shownFor}}s
</ng-template>
```
```ts
export class SomeComponent implements AfterViewInit, OnDestroy {
  @ViewChild('tooltipInstance') tooltipInstance: NzbTooltipDirective;
  shownFor: number = 0;
  private sub: Subscription;
  private interval: any;
  ngAfterViewInit() {
    this.sub = this.tooltipInstance.status.subscribe((status: string) => {
      switch(status) {
        case 'show':
          this.shownFor = 0;
          this.interval = setInterval(() =>{
            this.shownFor++;
          }, 1000);
          break;
        case 'hidden':
          if (this.interval) {
            clearInterval(this.interval);
            this.interval = null;
          }
          break;
      }
    });
  }
  ngOnDestroy() {
    if (this.interval) {
      clearInterval(this.interval);
    }
    this.sub.unsubscribe();
  }
}
```
## Inputs

`nzbTooltipTitle: TemplateRef` Optional. 

`nzbTooltipOptions: any` Optional. 