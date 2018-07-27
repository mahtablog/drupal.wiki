Welcome to the drupal wiki!
use Drupal\Core\Routing;

function bartik_preprocess(&$vars) {
	
$parameters = \Drupal::request()->query->get('title');
  $vars['global_var_name'] = $parameters;

}