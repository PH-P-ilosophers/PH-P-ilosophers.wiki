# User Roles 

### The different Users added to the website. Their given roles, Emails, User Names and Passwords are also listed.

| User Name | Password | User Type | Email Address |
| -------- | -------- | --------- | ------------- |
| JarryWarry | Peanut*104 | Subscriber | jared.defour@my.uwi.edu |
| SajiePoo | PoodleRanger789 | Author | sajdah.alrazi@my.uwi.edu |
| Markey | L1nt_Roll3rz816 | Editor | mark.lessey1@my.uwi.edu |
| php | pass | Admin | dev-email@wpengine.local | 
| Saremaya | lesseylanis01 | Author | jareddefour62@gmail.com |

# Queries 

## Previous Events Query
```
$date = date("Ymd");
$query = new WP_Query(array(
    'posts_per_page' => -1,
    "post_type" => "Events",
    "meta_key" => "event-date",
    "meta_value" => $date,
    "meta_compare" => "<",
    'paged' => $paged,
    "orderby" => "meta_value",
    "order" => "DESC",
));
```

### Description

The above query is used to fetch the previous events, providing pagination to allow the user to cycle between all. There is also a mirrored version of this functionality found in the upcoming events which provides the same functionality

## Dynamic Landing Page Query
```
function get_random_post_type()
{
	$post_types = array("islamicreminders", 'livestreaming', 'events');
	$index = rand(0, count($post_types) - 1);
	$index2 = rand(0, count($post_types) - 1);
	return $post_types[$index];
}

$query = new WP_Query(array(
	'posts_per_page' => 2,
	"post_type" => get_random_post_type(),
	'order_by' => 'publish_date',
	"order" => "ASC",
));

```

### Description

The above query works in tandem with a function which returns a random post type. The query is used to provide dynamic content to the user on each reload, allowing for a unique landing page experience.

***Addition***

One change that should have been made to this function that was not initially apparent with the limited content used, is to switch the order from ASC to DESC to make it work such that the content will be even more dynamic. The functionality should have also been extracted into a plugin to allow the user to add more event types from the dashboard to provide further extensibility of the website


## Associated Events Query

```
$query = new WP_Query(array(
    'posts_per_page' => -1,
    "post_type" => "Events",
    "order" => "DESC",
    'meta_query' => array(
        array(
            'key' => 'event-type',
            'compare' => 'LIKE',
            'value' => "" . get_the_ID() . ""
        )
    )
));
```
### Description

The above query is used to fetch a list of all events associated with the chosen event type. This allows a list of associated events to be listed on the page


