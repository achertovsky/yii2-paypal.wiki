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
