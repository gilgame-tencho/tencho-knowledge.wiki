
## AWSの『常に無料枠』を有効活用したいシリーズ

### LamdaとEventBridgeとSQSでSlack通知する

Lamdaではまったこと。
* NodeV14以降はimportできない。
https://qiita.com/Nao9syu/items/554bd8561ddc6182e8dc


TODO：
* あとで構成図書く
* あとでLamdaにSlackリクエスト仕込む

```
const https = require('https');

exports.handler = function(event){
    const url = 'https://hooks.slack.com/services/xxx/xxx/xxx';
    const options = {
        'method': 'POST',
        'headers': {
            "Content-Type": "application/json",
        }
    }
    let t = new Date().toLocaleString({ timeZone: 'Asia/Tokyo' }).split(' ')[1];
    let msg = `こちらはAWSです。ただいまの時刻は ${t} です。`;
    let data = JSON.stringify({
      text: msg,
    });

    const request = https.request(url, options);
    request.write(data);
    request.end();

}

```

* あとでLamda設定手順書く
* あとでEventBridge設定書く
* あとでSQS設定と無料枠試算を書く

無料枠はこちら
[AWS 無料利用枠](https://aws.amazon.com/jp/free/?gclid=Cj0KCQiA3eGfBhCeARIsACpJNU_g4L-uQd1q2gbo6KzAFrLvb41q2VDk_Ikbll-oRHH_LpxfTDWTVt4aAoxoEALw_wcB&trk=2f1fab87-e0c1-4d0a-984a-39b537e9a901&sc_channel=ps&s_kwcid=AL!4422!3!568105078052!e!!g!!aws%20%E7%84%A1%E6%96%99%E5%88%A9%E7%94%A8%E6%9E%A0&ef_id=Cj0KCQiA3eGfBhCeARIsACpJNU_g4L-uQd1q2gbo6KzAFrLvb41q2VDk_Ikbll-oRHH_LpxfTDWTVt4aAoxoEALw_wcB:G:s&s_kwcid=AL!4422!3!568105078052!e!!g!!aws%20%E7%84%A1%E6%96%99%E5%88%A9%E7%94%A8%E6%9E%A0&all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc&awsf.Free%20Tier%20Types=tier%23always-free&awsf.Free%20Tier%20Categories=*all&awsm.page-all-free-tier=2)
