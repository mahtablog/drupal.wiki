Welcome to the drupal wiki!
use Drupal\Core\Routing;

function bartik_preprocess(&$vars) {
	
$parameters = \Drupal::request()->query->get('title');
  $vars['global_var_name'] = $parameters;

}


//Notice 
Notice: Undefined index: value in date_local_date() (line 145 of /home/cbonedev/public_html/sites/all/modules/date/date_elements.inc).
Notice: Undefined index: value in date_local_date() (line 145 of /home/cbonedev/public_html/sites/all/modules/date/date_elements.inc).
Notice: Undefined index: value in date_local_date() (line 145 of /home/cbonedev/public_html/sites/all/modules/date/date_elements.inc).

Fixes
  foreach ($process as $processed) {
    if (!isset($element['#default_value'][$processed])) {
      if (empty($element['#default_value']) || !is_array($element['#default_value'])) {
        $element['#default_value'] = array();
      }
      $element['#default_value'][$processed] = '';
    }
    $date = date_local_date($element['#default_value'], $element['#date_timezone'], $field, $instance, $processed);
    $element['#default_value'][$processed] = is_object($date) ? date_format($date, DATE_FORMAT_DATETIME) : '';
  }