Note: Most of Input/Output are direct mapping to mapbox-gl objects, others Input/Output are noted [ngx].

## mgl-map [Mapbox GL API](https://www.mapbox.com/mapbox-gl-js/api#map)
### Example
```typescript
...
@Component({
  template: `
  <mgl-map
    #map
    [style]="'mapbox://styles/mapbox/streets-v9'"
    [zoom]="9"
    [center]="[-74.50, 40]"
  ></mgl-map>
  `,
...
})
export class DisplayMapComponent implements AfterViewInit {
  @ViewChild('map') map: MapComponent;
...
  ngAfterViewInit() {
    this.map.load.first().subscribe(() => {
      console.log(this.map.mapInstance); // Mapbox GL original Map object
    });
  }
}
```
### Inputs
Init only:
* **hash**: `boolean`
* **refreshExpiredTiles**: `boolean`
* **failIfMajorPerformanceCaveat**: `boolean`
* **classes**: `string[]`
* **bearingSnap**: `number`
* **interactive**: `boolean`
* **pitchWithRotate**: `boolean`
* **attributionControl**: `boolean`
* **logoPosition**: `'top-left' | 'top-right' | 'bottom-left' | 'bottom-right'`
* **maxTileCacheSize**: `number`
* **localIdeographFontFamily**: `string`
* **preserveDrawingBuffer**: `boolean`
* **renderWorldCopies**: `boolean`
* **trackResize**: `boolean`
* **transformRequest**: `Function`
* [ngx] **accessToken**: `string` https://www.mapbox.com/mapbox-gl-js/api/#accesstoken
* [ngx] **customMapboxApiUrl**: `string` Change url of `mapbox://` (set config.API_URL)

Dynamic:
* **minZoom**: `number`
* **maxZoom**: `number`
* **scrollZoom**: `boolean`
* **dragRotate**: `boolean`
* **touchZoomRotate**: `boolean`
* **doubleClickZoom**: `boolean`
* **keyboard**: `boolean`
* **dragPan**: `boolean`
* **boxZoom**: `boolean`
* **style**: `Style | string`
* **center**: `LngLatLike`
* **zoom**: `number`
* **maxBounds**: [`LngLatBoundsLike`](https://www.mapbox.com/mapbox-gl-js/api/#lnglatboundslike)
* **bearing**: `number`
* **pitch**: `number`
* [ngx] **movingMethod**: `'jumpTo' | 'easeTo' | 'flyTo'` _(Default: `'flyTo'`)_ Define the method used when changing the center or zoom position.
* [ngx] **fitBounds**: [`LngLatBoundsLike`](https://www.mapbox.com/mapbox-gl-js/api/#lnglatboundslike) If set, the map will center on the given coordinates
* [ngx] **fitBoundsOptions** https://www.mapbox.com/mapbox-gl-js/api/#map#fitbounds
* [ngx] **flyToOptions** https://www.mapbox.com/mapbox-gl-js/api/#map#flyto
* [ngx] **centerWithPanTo**: `boolean` If set to true, then [panTo](https://www.mapbox.com/mapbox-gl-js/api/#map#panto) is used instead of the specified method in **movingMethod** (if only **center** is changed, see live-update-feature example)

### Outputs
* **resize**: `void`
* **remove**: `void`
* **mouseDown**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **mouseUp**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **mouseMove**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **click**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **dblClick**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **mouseEnter**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **mouseLeave**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **mouseOver**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **mouseOut**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **contextMenu**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **touchStart**: [`MapTouchEvent`](https://www.mapbox.com/mapbox-gl-js/api/#maptouchevent)
* **touchEnd**: [`MapTouchEvent`](https://www.mapbox.com/mapbox-gl-js/api/#maptouchevent)
* **touchMove**: [`MapTouchEvent`](https://www.mapbox.com/mapbox-gl-js/api/#maptouchevent)
* **touchCancel**: [`MapTouchEvent`](https://www.mapbox.com/mapbox-gl-js/api/#maptouchevent)
* **moveStart**: [`DragEvent`](https://developer.mozilla.org/fr/docs/Web/API/DragEvent)
* **move**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#maptouchevent) `|` [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **moveEnd**: [`DragEvent`](https://developer.mozilla.org/fr/docs/Web/API/DragEvent)
* **dragStart**: [`DragEvent`](https://developer.mozilla.org/fr/docs/Web/API/DragEvent)
* **drag**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#maptouchevent) `|` [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **dragEnd**: [`DragEvent`](https://developer.mozilla.org/fr/docs/Web/API/DragEvent)
* **zoomStart**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#maptouchevent) `|` [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **zoomChange**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#maptouchevent) `|` [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **zoomEnd**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#maptouchevent) `|` [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **rotateStart**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#maptouchevent) `|` [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **rotate**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#maptouchevent) `|` [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **rotateEnd**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#maptouchevent) `|` [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **pitchStart**
* **pitchChange**
* **pitchEnd**
* **boxZoomStart**: [`MapBoxZoomEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapboxzoomevent)
* **boxZoomEnd**: [`MapBoxZoomEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapboxzoomevent)
* **boxZoomCancel**: [`MapBoxZoomEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapboxzoomevent)
* **webGlContextLost**: `void`
* **webGlContextRestored**: `void`
* **load**
* **render**: `void`
* **error**
* **data**
* **styleData**
* **sourceData**
* **dataLoading**
* **styleDataLoading**
* **sourceDataLoading**

## mgl-layer [Mapbox GL style spec](https://www.mapbox.com/mapbox-gl-js/style-spec/#layers)
### Example
```html
...
<mgl-map
  ...
>
  <mgl-layer
    id="state-borders"
    type="line"
    source="states"
    [paint]="{
      'line-color': '#627BC1',
      'line-width': 2
    }"
  ></mgl-layer>
</mgl-map>
```
### Inputs
Init only:
* **id**: `string` _(Required)_
* **source**: `string | `[`Source`](https://www.mapbox.com/mapbox-gl-js/style-spec/#sources)
* **type**: `'symbol' | 'fill' | 'line' | 'circle' | 'fill-extrusion' | 'raster' | 'background' | 'heatmap'`
* **metadata**: `any`
* **sourceLayer**: `string`

Dynamic:
* **filter**: `any[]`
* **layout**: [`Layout`](https://www.mapbox.com/mapbox-gl-js/style-spec/#layout-property)
* **paint**: [`Paint`](https://www.mapbox.com/mapbox-gl-js/style-spec/#paint-property)
* **minzoom**: `number`
* **maxzoom**: `number`
* [ngx] **before**: `string` The ID of an existing layer to insert the new layer before. If this argument is omitted, the layer will be appended to the end of the layers array. https://www.mapbox.com/mapbox-gl-js/api/#map#addlayer

### Outputs
* **click**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **mouseEnter**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **mouseLeave**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)
* **mouseMove**: [`MapMouseEvent`](https://www.mapbox.com/mapbox-gl-js/api/#mapmouseevent)