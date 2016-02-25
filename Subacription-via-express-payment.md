METHOD 1:

```
use yii\helpers\Url;

$numericValue = 15;
//or
$numericValue = 15.2;
return $this->redirect(Url::toRoute(['/payment/payment/subscription-express-create', 'price' => $numericValue]));
```