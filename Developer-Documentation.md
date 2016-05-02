## Magento sites with Bootstrap js

If you're theme already support bootstrap disable bootstrap js in Tbslider

1. Open code/stepzerosolutions/tbslider/view/frontend/werb/js/tbslider.js
2. Remove line 14
<code>	"sz/bootstrap" </code>

## THEMES
Tbslider support custom themes.

Themes can be include in <code>Model/Templates</code> folder.

Please refer this FullWidth Template
https://github.com/stepzerosolutions/tbslider/blob/Development/Model/Templates/Fullwidth.php


After the template development you need to assign the new template in helper/data.php
<code>
	public function getSliderTypeName(){
		return array( '0' => __('Full Width'), '1' => __('Slider Type 1'), '2' => __('Slider Type 2') );
	}
</code>




