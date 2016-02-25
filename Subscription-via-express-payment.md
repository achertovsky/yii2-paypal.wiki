subscription express create can accept next values:  
```
VALUE NAME   | TYPE              | Default    | Description  
price        | numeric           | (required) | Any numeric value to assign price  
modelId      | int               | null       | If you have no model - set it null   
period       | int               | 30         | Period of days when money will be charged from account  
description  | string            | null       | As default it will be set as price and period in payment page  
```

Easiest way to create monthly subscription is just send there price:

```
use yii\helpers\Url;

$numericValue = 15;
//or
$numericValue = 15.2;
return $this->redirect(Url::toRoute(['/payment/payment/subscription-express-create', 'price' => $numericValue]));
```

More secured way is create model previously and redirect to `/payment/payment/subscription-express-create`

```
        use Yii;
        use achertovsky\paypal\models\PaypalSubscriptionExpress;


        $numericValue = 15;
        //or
        $numericValue = 15.2;

        $subscription = new PaypalSubscriptionExpress();
        $subscription->setScenario('prepare');
        $subscription->setAttributes([
            'user_id' => 1,
            'price' => $numericValue,
            'currency' => Yii::$app->getModule('payment')->currency,
            'period' => 30,
            'description' => 'This is description flow from module wiki'
        ]);
        $subscription->save();
        return $this->redirect(Url::toRoute(['/payment/payment/subscription-express-create', 'price' => $numericValue, 'modelId' => $subscription->id]));
```
