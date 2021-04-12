There are 2 additional params - `cpv`, `hbt`, that are always added to the tracking URL.
The description of all special params can be found [here](https://pubnativegmbh.atlassian.net/wiki/spaces/EO/pages/1104805252/Event+Service+formerly+known+as+Event+Tracker+API)
When firing certain events, TagJS may send the `hbt` and `pul` url parameters for the heartbeat and pulse event timers. Heartbeat is the integer time measurement starting from ad load. Pulse is the integer time measurement from the first user interaction event until the last user interaction event. 

All additional params:
* x
* poi
* lat
* long
* cpv
* hbt
* u
* o
* lacc
* la
* pul(optional - depends on the first user interaction)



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
`{trackbase}&e=cta_tap&o=score&cpv=1.6.0&hbt=93&pul=91`  
`{trackbase}&e=cta_tap&o=shoot&cpv=1.6.0&hbt=92&pul=90`  
* o
* cpv
* hbt
* pul(optional - depends on the first user interaction)


#### `cta_face`
_Never saw being fired._

#### `cta_call`
`{trackbase}&e=cta_call&cpv=1.6.0&hbt=10&pul=5&u=tel%3A555-324-5678`
* cpv
* hbt
* pul(optional - depends on the first user interaction)
* u

#### `cta_cal`
_Never saw being fired._

#### `cta_map`
`{trackbase}&e=cta_map&cpv=1.6.0&hbt=10&pul=6&u=https%3A%2F%2Fmaps.google.com%2Fmaps%3Fq%3D5335%2520Wisconsin%2520Ave%2520NW%252C%2520Washington%252C%2520DC%252020015`
* cpv
* hbt
* pul(optional - depends on the first user interaction)
* u

#### `refresh`
`{trackbase}&e=refresh&x=3.64&poi=9090937&lat=33.126&long=-117.326&lacc=50&la=1618221866657&cpv=1.7.0&hbt=1`
* x
* poi
* lat
* long
* lacc
* la
* cpv
* hbt

#### `cta_tap_refresh`
_Never saw being fired._

#### `cta_twit`
_Never saw being fired._

#### `cta_lp`
`{trackbase}&e=cta_lp&o=slide-3&cpv=1.7.0&hbt=11&pul=10&u=https%3A%2F%2Fwww.walmart.com%2Fbrowse%2Fhallmark-pick-up-today-cards-and-gift-wrap%2F0%2F0%2F%3F_refineresult%3Dtrue%26_be_shelf_id%3D9067973%26search_sort%3D100%26facet%3Dshelf_id%3A9067973`
* o(optional - depends on the type of the creative)
* cpv
* hbt
* pul(optional - depends on the first user interaction)
* u

#### `cta_video`
`{trackbase}&e=cta_video&cpv=1.7.0&hbt=4&pul=2`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `cta_swipe` 
`{trackbase}&e=cta_swipe&o=auto-slide5&cpv=1.7.0&hbt=20&pul=16`  
`{trackbase}&e=cta_swipe&o=manual-slide2&cpv=1.7.0&hbt=40&pul=36`  
* o
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `cta_save_coupon`
_Never saw being fired._

#### `cta_email`
_Never saw being fired._

#### `video0`
`{trackbase}&e=video0&cpv=1.7.0&hbt=19&pul=16`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `video25`
`{trackbase}&e=video25&cpv=1.7.0&hbt=19&pul=16`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `video50`
`{trackbase}&e=video50&cpv=1.7.0&hbt=19&pul=16`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `video75`
`{trackbase}&e=video75&cpv=1.7.0&hbt=19&pul=16`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `video100`
`{trackbase}&e=video100&cpv=1.7.0&hbt=19&pul=16`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `duration`
_Never saw being fired._

#### `error`
Real event but never saw fired. Probably the params list is the following.
* o // the value is mapbox_rate_limit
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `heartbeat`
_Never saw being fired._

#### `disclose`
`{trackbase}&e=disclose&o=daa&cpv=1.7.0&hbt=1&u=https%3A%2F%2Fwww.verve.com%2Foptout%2F`
* o
* cpv
* hbt
* u

#### `cta_scroll_map`
`{trackbase}&e=cta_scroll_map&cpv=1.7.0&hbt=81&pul=2`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `cta_swipe_poi`
`{trackbase}&e=cta_swipe_poi&o=poi1&cpv=1.7.0&hbt=107&pul=28`
* o
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `auto_video0`
`{trackbase}&e=auto_video0&cpv=1.7.0&hbt=3&pul=2`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `auto_video25`
`{trackbase}&e=auto_video25&cpv=1.7.0&hbt=3&pul=2`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `auto_video50`
`{trackbase}&e=auto_video50&cpv=1.7.0&hbt=3&pul=2`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `auto_video75`
`{trackbase}&e=auto_video75&cpv=1.7.0&hbt=3&pul=2`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `auto_video100`
`{trackbase}&e=auto_video100&cpv=1.7.0&hbt=3&pul=2`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `auto_panel_video100`
`{trackbase}&e=auto_panel_video100&cpv=1.7.0&hbt=11&pul=6`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `auto_panel_video_75`
`{trackbase}&e=auto_panel_video75&cpv=1.7.0&hbt=11&pul=6`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `auto_panel_video_50`
`{trackbase}&e=auto_panel_video50&cpv=1.7.0&hbt=11&pul=6`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `auto_panel_video_25`
`{trackbase}&e=auto_panel_video25&cpv=1.7.0&hbt=11&pul=6`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `auto_panel_video_0`
`{trackbase}&e=auto_panel_video0&cpv=1.7.0&hbt=11&pul=6`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `auto_video100_loop`
{trackbase}&e=auto_video100_loop&cpv=1.7.0&hbt=25&pul=25
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `cta_mute`
`{trackbase}&e=cta_mute&cpv=1.7.0&hbt=7&pul=5`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `cta_unmute`
`{trackbase}&e=cta_unmute&cpv=1.7.0&hbt=4&pul=3`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `initial_scroll_quartile_0`
_Never saw being fired._

#### `initial_scroll_quartile_25`
_Never saw being fired._

#### `initial_scroll_quartile_50`
_Never saw being fired._

#### `initial_scroll_quartile_75`
_Never saw being fired._

#### `initial_scroll_quartile_100`
_Never saw being fired._

#### `repeat_scroll_quartile_0`
_Never saw being fired._

#### `repeat_scroll_quartile_25`
_Never saw being fired._

#### `repeat_scroll_quartile_50`
_Never saw being fired._

#### `repeat_scroll_quartile_75`
_Never saw being fired._

#### `repeat_scroll_quartile_100`
_Never saw being fired._

#### `close_transparent_portion`
`{trackbase}&e=close_transparent_portion&cpv=1.7.0&hbt=2&pul=0`
* cpv
* hbt
* pul(optional - depends on the first user interaction)

#### `cinemagraph`
_Never saw being fired._

#### `cinemagraph_100`
_Never saw being fired._

#### `visibility:true`
_Private event._

#### `visibility:false`
_Private event._

#### `subscribe:visibility:failed`
_Private event._

