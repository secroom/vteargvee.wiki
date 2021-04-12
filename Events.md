There are 2 additional params that are always added to the tracking URL.
* cpv
* hbt

The description of all special params can be found [here](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)

#### `imp`
`{trackbase}&e=imp&cpv=1.7.0&hbt=0`
* cpv
* hbt

#### `imp_poi`
`{trackbase}e=imp_poi&x=3.34&poi=9090937&lat=33.1785&long=-117.3301&cpv=1.7.0&hbt=0`
* x
* poi
* lat
* long
* cpv
* hbt

#### `click`
`{trackbase}&e=click&cpv=1.7.0&hbt=2&pul=0`
* pul TBU
* cpv
* hbt

#### `cta_tap`
#### `cta_face`
#### `cta_call`
#### `cta_cal`
#### `cta_map`
#### `refresh`
#### `cta_tap_refresh`
#### `cta_twit`
#### `cta_lp`
#### `cta_video`
#### `cta_video`
#### `cta_video`
#### `cta_video`


'cta_tap',
'cta_face',
'cta_call',
'cta_cal',
'cta_map',
'refresh',
'cta_tap_refresh',
'cta_twit',
'cta_lp',
'cta_video',
'cta_swipe',
'cta_save_coupon',
'cta_email',
'video0',
'video25',
'video50',
'video75',
'video100',
'duration',
'error',
'heartbeat',
'disclose', 

export const VALID_EVENTS = [
  'imp',
  'imp_poi',
  'click',
  'cta_tap',
  'cta_face',
  'cta_call',
  'cta_cal',
  'cta_map',
  'refresh',
  'cta_tap_refresh',
  'cta_twit',
  'cta_lp',
  'cta_video',
  'cta_swipe',
  'cta_save_coupon',
  'cta_email',
  'video0',
  'video25',
  'video50',
  'video75',
  'video100',
  'duration',
  'error',
  'heartbeat',
  'disclose', // daa ad choices
  // new events for ad dev below
  'cta_scroll_map',
  'cta_swipe_poi',
  'auto_video0',
  'auto_video25',
  'auto_video50',
  'auto_video75',
  'auto_video100',
  'auto_panel_video100',
  'auto_panel_video_75',
  'auto_panel_video_50',
  'auto_panel_video_25',
  'auto_panel_video_0',
  'auto_video100_loop',
  'cta_mute',
  'cta_unmute',
  'initial_scroll_quartile_0',
  'initial_scroll_quartile_25',
  'initial_scroll_quartile_50',
  'initial_scroll_quartile_75',
  'initial_scroll_quartile_100',
  'repeat_scroll_quartile_0',
  'repeat_scroll_quartile_25',
  'repeat_scroll_quartile_50',
  'repeat_scroll_quartile_75',
  'repeat_scroll_quartile_100',
  'close_transparent_portion',
  'cinemagraph',
  'cinemagraph_100',
  'visibility:true',
  'visibility:false',
  'subscribe:visibility:failed'
];

export const PULSE_EVENTS = [
  'click',
  'cta_tap',
  'cta_face',
  'cta_call',
  'cta_cal',
  'cta_map',
  'cta_twit',
  'cta_lp',
  'cta_video',
  'cta_swipe',
  'cta_save_coupon',
  'cta_email',
  'video0',
  'video25',
  'video50',
  'video75',
  'video100',
  'cta_scroll_map',
  'cta_swipe_poi',
  'auto_video0',
  'auto_video25',
  'auto_video50',
  'auto_video75',
  'auto_video100',
  'auto_panel_video100',
  'auto_panel_video_75',
  'auto_panel_video_50',
  'auto_panel_video_25',
  'auto_panel_video_0',
  'auto_video100_loop',
  'cta_mute',
  'cta_unmute',
  'initial_scroll_quartile_0',
  'initial_scroll_quartile_25',
  'initial_scroll_quartile_50',
  'initial_scroll_quartile_75',
  'initial_scroll_quartile_100',
  'repeat_scroll_quartile_0',
  'repeat_scroll_quartile_25',
  'repeat_scroll_quartile_50',
  'repeat_scroll_quartile_75',
  'repeat_scroll_quartile_100',
  'close_transparent_portion',
  'cinemagraph',
  'cinemagraph_100',
  'visibility:false',
];