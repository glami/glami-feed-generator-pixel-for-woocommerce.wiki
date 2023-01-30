Here is a list of common questions about GLAMI feed generator + PiXel

## What can I do if the XML file does not refresh automatically?
In case you want the XML output via cron job or WP CLI and not WP Cron, you need to call the cron.php file

Cron:

php -d memory_limit=4G /home/www/example.com/wp-content/plugins/glami-feed-generator-pixel-for-woocommerce/cron.php

WP-CLI:

wp glami generate

## What should I do if the pixel is not working?
If the pixel is not working properly, make sure you have filled in the “Pixel Key” field correctly and without any unwanted spaces.

## What should I do if they ask me to see the entire category path?
Our plugin supports Yoast SEO primary category and Rank Math primary category, so it pulls this path from the category you’ve chosen as primary. Otherwise it fetches the first selected class, and if that is a parent, it cannot be seen as a path in the XML file. Alternatively, you will need to have only the final category selected.

Can I modify the delivery date field in the xml?
If the product is available, our plugin sends by default availability 0, which is accepted by Glami.