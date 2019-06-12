[
{"type":"header","version":"4.8.5","comment":"Export to JSON plugin for PHPMyAdmin"},
{"type":"database","name":"ishop_db"},
{"type":"table","name":"attribute_group","database":"ishop_db","data":
[
{"id":"1","title":"Материал"},
{"id":"2","title":"Застёшка"},
{"id":"3","title":"Тип кожи"},
{"id":"4","title":"Производитель"},
{"id":"5","title":"Вид"}
]
}
,{"type":"table","name":"attribute_product","database":"ishop_db","data":
[
{"attr_id":"1","product_id":"1"},
{"attr_id":"2","product_id":"4"},
{"attr_id":"2","product_id":"5"},
{"attr_id":"2","product_id":"11"},
{"attr_id":"2","product_id":"15"},
{"attr_id":"2","product_id":"16"},
{"attr_id":"2","product_id":"17"},
{"attr_id":"2","product_id":"20"},
{"attr_id":"2","product_id":"21"},
{"attr_id":"2","product_id":"22"},
{"attr_id":"3","product_id":"12"},
{"attr_id":"3","product_id":"23"},
{"attr_id":"3","product_id":"24"},
{"attr_id":"3","product_id":"25"},
{"attr_id":"3","product_id":"26"},
{"attr_id":"4","product_id":"2"},
{"attr_id":"4","product_id":"3"},
{"attr_id":"4","product_id":"27"},
{"attr_id":"4","product_id":"28"},
{"attr_id":"5","product_id":"1"},
{"attr_id":"5","product_id":"4"},
{"attr_id":"5","product_id":"5"},
{"attr_id":"5","product_id":"12"},
{"attr_id":"5","product_id":"13"},
{"attr_id":"6","product_id":"2"},
{"attr_id":"6","product_id":"29"},
{"attr_id":"6","product_id":"30"},
{"attr_id":"6","product_id":"31"},
{"attr_id":"6","product_id":"32"},
{"attr_id":"6","product_id":"33"},
{"attr_id":"7","product_id":"3"},
{"attr_id":"7","product_id":"6"},
{"attr_id":"8","product_id":"1"},
{"attr_id":"9","product_id":"2"},
{"attr_id":"9","product_id":"14"},
{"attr_id":"10","product_id":"4"},
{"attr_id":"10","product_id":"5"},
{"attr_id":"10","product_id":"13"},
{"attr_id":"11","product_id":"7"},
{"attr_id":"11","product_id":"8"},
{"attr_id":"11","product_id":"9"},
{"attr_id":"11","product_id":"10"},
{"attr_id":"12","product_id":"1"},
{"attr_id":"14","product_id":"3"},
{"attr_id":"16","product_id":"1"},
{"attr_id":"16","product_id":"4"},
{"attr_id":"16","product_id":"5"}
]
}
,{"type":"table","name":"attribute_value","database":"ishop_db","data":
[
{"id":"1","value":"Механика с автоподзаводом","attr_group_id":"1"},
{"id":"2","value":"Механика с ручным заводом","attr_group_id":"1"},
{"id":"3","value":"Кварцевый от батарейки","attr_group_id":"1"},
{"id":"4","value":"Кварцевый от солнечного аккумулятора","attr_group_id":"1"},
{"id":"5","value":"Сапфировое","attr_group_id":"2"},
{"id":"6","value":"Минеральное","attr_group_id":"2"},
{"id":"7","value":"Полимерное","attr_group_id":"2"},
{"id":"8","value":"Стальной","attr_group_id":"3"},
{"id":"9","value":"Кожаный","attr_group_id":"3"},
{"id":"10","value":"Каучуковый","attr_group_id":"3"},
{"id":"11","value":"Полимерный","attr_group_id":"3"},
{"id":"12","value":"Нержавеющая сталь","attr_group_id":"4"},
{"id":"13","value":"Титановый сплав","attr_group_id":"4"},
{"id":"14","value":"Латунь","attr_group_id":"4"},
{"id":"15","value":"Полимер","attr_group_id":"4"},
{"id":"16","value":"Керамика","attr_group_id":"4"},
{"id":"17","value":"Алюминий","attr_group_id":"4"},
{"id":"18","value":"Аналоговые","attr_group_id":"5"},
{"id":"19","value":"Цифровые","attr_group_id":"5"}
]
}
,{"type":"table","name":"brand","database":"ishop_db","data":
[
{"id":"1","title":"Gucci","alias":"casio","img":"abt-1.jpg","description":"Новое поступление"},
{"id":"2","title":"Mayer","alias":"citizen","img":"abt-2.jpg","description":"Новое поступление"},
{"id":"3","title":"London","alias":"royal-london","img":"abt-3.jpg","description":"Новое поступление"},
{"id":"4","title":"Seiko","alias":"seiko","img":"seiko.png","description":null},
{"id":"5","title":"Diesel","alias":"diesel","img":"diesel.png","description":null}
]
}
,{"type":"table","name":"category","database":"ishop_db","data":
[
{"id":"1","title":"Мужское","alias":"men","parent_id":"0","keywords":"Мужское","description":"Мужское"},
{"id":"2","title":"Женское","alias":"women","parent_id":"0","keywords":"Женское","description":"Женское"},
{"id":"3","title":"Детское","alias":"kids","parent_id":"0","keywords":"Детское","description":"Детское"},
{"id":"4","title":"Электронные","alias":"elektronnye","parent_id":"1","keywords":"Электронные","description":"Электронные"},
{"id":"5","title":"Механические","alias":"mehanicheskie","parent_id":"1","keywords":"mehanicheskie","description":"mehanicheskie"},
{"id":"6","title":"Casio","alias":"casio","parent_id":"4","keywords":"Casio","description":"Casio"},
{"id":"7","title":"Citizen","alias":"citizen","parent_id":"4","keywords":"Citizen","description":"Citizen"},
{"id":"8","title":"Royal London","alias":"royal-london","parent_id":"5","keywords":"Royal London","description":"Royal London"},
{"id":"9","title":"Seiko","alias":"seiko","parent_id":"5","keywords":"Seiko","description":"Seiko"},
{"id":"10","title":"Epos","alias":"epos","parent_id":"5","keywords":"Epos","description":"Epos"},
{"id":"11","title":"Электронные","alias":"elektronnye-11","parent_id":"2","keywords":"Электронные","description":"Электронные"},
{"id":"12","title":"Механические","alias":"mehanicheskie-12","parent_id":"2","keywords":"Механические","description":"Механические"},
{"id":"13","title":"Adriatica","alias":"adriatica","parent_id":"11","keywords":"Adriatica","description":"Adriatica"},
{"id":"14","title":"Anne Klein","alias":"anne-klein","parent_id":"12","keywords":"Anne Klein","description":"Anne Klein"},
{"id":"19","title":"Электронные","alias":"elektronnye-31","parent_id":"3","keywords":"Электронные","description":"Электронные"},
{"id":"20","title":"Механические","alias":"mehanicheskie-32","parent_id":"3","keywords":"Механические","description":"Механические"}
]
}
,{"type":"table","name":"currency","database":"ishop_db","data":
[
{"id":"1","title":"Рубль","code":"RUB","symbol_left":"","symbol_right":"руб.","value":"64.00","base":"0"},
{"id":"2","title":"Доллар","code":"USD","symbol_left":"$","symbol_right":"","value":"1.00","base":"1"},
{"id":"3","title":"Евро","code":"EUR","symbol_left":"€","symbol_right":"","value":"0.88","base":"0"}
]
}
,{"type":"table","name":"gallery","database":"ishop_db","data":
[
{"id":"1","product_id":"2","img":"s-1.jpg"},
{"id":"2","product_id":"2","img":"s-2.jpg"},
{"id":"3","product_id":"2","img":"s-3.jpg"}
]
}
,{"type":"table","name":"modification","database":"ishop_db","data":
[
{"id":"1","product_id":"1","title":"Серый","price":"300"},
{"id":"2","product_id":"1","title":"Коричневый","price":"300"},
{"id":"3","product_id":"1","title":"Чёрный","price":"305"},
{"id":"4","product_id":"1","title":"Красный","price":"310"},
{"id":"5","product_id":"2","title":"Серый","price":"80"},
{"id":"6","product_id":"2","title":"Красный","price":"70"}
]
}
,{"type":"table","name":"order","database":"ishop_db","data":
[

]
}
,{"type":"table","name":"order_product","database":"ishop_db","data":
[

]
}
,{"type":"table","name":"product","database":"ishop_db","data":
[
{"id":"1","category_id":"6","brand_id":"1","title":"Casio MRP-700-1AVEF","alias":"casio-mrp-700-1avef","content":null,"price":"300","old_price":"0","status":"1","keywords":null,"description":null,"img":"p-1.png","hit":"0"},
{"id":"2","category_id":"6","brand_id":"1","title":"Casio MQ-24-7BUL","alias":"casio-mq-24-7bul","content":"<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam tristique, diam in consequat iaculis, est purus iaculis mauris, imperdiet facilisis ante ligula at nulla. Quisque volutpat nulla risus, id maximus ex aliquet ut. Suspendisse potenti. Nulla varius lectus id turpis dignissim porta. Quisque magna arcu, blandit quis felis vehicula, feugiat gravida diam. Nullam nec turpis ligula. Aliquam quis blandit elit, ac sodales nisl. Aliquam eget dolor eget elit malesuada aliquet. In varius lorem lorem, semper bibendum lectus lobortis ac.<\/p>\n\n                                            <p>Mauris placerat vitae lorem gravida viverra. Mauris in fringilla ex. Nulla facilisi. Etiam scelerisque tincidunt quam facilisis lobortis. In malesuada pulvinar neque a consectetur. Nunc aliquam gravida purus, non malesuada sem accumsan in. Morbi vel sodales libero.<\/p>","price":"70","old_price":"80","status":"1","keywords":null,"description":null,"img":"p-2.png","hit":"1"},
{"id":"3","category_id":"6","brand_id":"1","title":"Casio GA-1000-1AER","alias":"casio-ga-1000-1aer","content":null,"price":"400","old_price":"0","status":"1","keywords":null,"description":null,"img":"p-3.png","hit":"1"},
{"id":"4","category_id":"7","brand_id":"2","title":"Citizen JP1010-00E","alias":"citizen-jp1010-00e","content":null,"price":"400","old_price":"0","status":"1","keywords":null,"description":null,"img":"p-4.png","hit":"1"},
{"id":"5","category_id":"7","brand_id":"2","title":"Citizen BJ2111-08E","alias":"citizen-bj2111-08e","content":null,"price":"500","old_price":"0","status":"1","keywords":null,"description":null,"img":"p-5.png","hit":"1"},
{"id":"6","category_id":"7","brand_id":"2","title":"Citizen AT0696-59E","alias":"citizen-at0696-59e","content":null,"price":"350","old_price":"355","status":"1","keywords":null,"description":null,"img":"p-6.png","hit":"1"},
{"id":"7","category_id":"6","brand_id":"3","title":"Q&Q Q956J302Y","alias":"q-and-q-q956j302y","content":null,"price":"20","old_price":"0","status":"1","keywords":null,"description":null,"img":"p-7.png","hit":"1"},
{"id":"8","category_id":"6","brand_id":"4","title":"Royal London 41040-01","alias":"royal-london-41040-01","content":null,"price":"90","old_price":"0","status":"1","keywords":null,"description":null,"img":"p-8.png","hit":"1"},
{"id":"9","category_id":"6","brand_id":"4","title":"Royal London 20034-02","alias":"royal-london-20034-02","content":null,"price":"110","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"10","category_id":"6","brand_id":"4","title":"Royal London 41156-02","alias":"royal-london-41156-02","content":"<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam tristique, diam in consequat iaculis, est purus iaculis mauris, imperdiet facilisis ante ligula at nulla. Quisque volutpat nulla risus, id maximus ex aliquet ut. Suspendisse potenti. Nulla varius lectus id turpis dignissim porta. Quisque magna arcu, blandit quis felis vehicula, feugiat gravida diam. Nullam nec turpis ligula. Aliquam quis blandit elit, ac sodales nisl. Aliquam eget dolor eget elit malesuada aliquet. In varius lorem lorem, semper bibendum lectus lobortis ac.<\/p>\n\n                                            <p>Mauris placerat vitae lorem gravida viverra. Mauris in fringilla ex. Nulla facilisi. Etiam scelerisque tincidunt quam facilisis lobortis. In malesuada pulvinar neque a consectetur. Nunc aliquam gravida purus, non malesuada sem accumsan in. Morbi vel sodales libero.<\/p>","price":"100","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"1"},
{"id":"11","category_id":"3","brand_id":"2","title":"Тестовый товар","alias":"testovyy-tovar","content":"контент...","price":"10","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"12","category_id":"7","brand_id":"2","title":"Часы 1","alias":"chasy-1","content":null,"price":"100","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"13","category_id":"7","brand_id":"2","title":"Часы 2","alias":"chasy-2","content":null,"price":"105","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"14","category_id":"7","brand_id":"2","title":"Часы 3","alias":"chasy-3","content":null,"price":"110","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"15","category_id":"7","brand_id":"2","title":"Часы 4","alias":"chasy-4","content":null,"price":"115","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"16","category_id":"7","brand_id":"2","title":"Часы 5","alias":"chasy-5","content":null,"price":"115","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"17","category_id":"7","brand_id":"2","title":"Часы 6","alias":"chasy-6","content":null,"price":"120","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"20","category_id":"7","brand_id":"2","title":"Часы 7","alias":"chasy-7","content":null,"price":"120","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"21","category_id":"7","brand_id":"2","title":"Часы 8","alias":"chasy-8","content":null,"price":"120","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"22","category_id":"7","brand_id":"2","title":"Часы 9","alias":"chasy-9","content":null,"price":"125","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"23","category_id":"7","brand_id":"2","title":"Часы 10","alias":"chasy-10","content":null,"price":"125","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"24","category_id":"7","brand_id":"2","title":"Часы 11","alias":"chasy-11","content":null,"price":"125","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"25","category_id":"7","brand_id":"2","title":"Часы 12","alias":"chasy-12","content":null,"price":"125","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"26","category_id":"7","brand_id":"2","title":"Часы 13","alias":"chasy-13","content":null,"price":"125","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"27","category_id":"7","brand_id":"2","title":"Часы 14","alias":"chasy-14","content":null,"price":"125","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"28","category_id":"7","brand_id":"2","title":"Часы 15","alias":"chasy-15","content":null,"price":"125","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"29","category_id":"7","brand_id":"2","title":"Часы 16","alias":"chasy-16","content":null,"price":"125","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"30","category_id":"7","brand_id":"2","title":"Часы 17","alias":"chasy-17","content":null,"price":"125","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"31","category_id":"7","brand_id":"2","title":"Часы 18","alias":"chasy-18","content":null,"price":"125","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"32","category_id":"7","brand_id":"2","title":"Часы 19","alias":"chasy-19","content":null,"price":"125","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"},
{"id":"33","category_id":"7","brand_id":"2","title":"Часы 20","alias":"chasy-20","content":null,"price":"125","old_price":"0","status":"1","keywords":null,"description":null,"img":"no_image.jpg","hit":"0"}
]
}
,{"type":"table","name":"related_product","database":"ishop_db","data":
[
{"product_id":"1","related_id":"2"},
{"product_id":"1","related_id":"5"},
{"product_id":"2","related_id":"5"},
{"product_id":"2","related_id":"10"},
{"product_id":"5","related_id":"1"},
{"product_id":"5","related_id":"7"},
{"product_id":"5","related_id":"8"}
]
}
,{"type":"table","name":"user","database":"ishop_db","data":
[
{"id":"1","login":"login","password":"$2y$10$9RAsC8qRfb7HwYEY4t4WUuuHPj7RoxFikt9jEoIU9rulWrq6DyGai","email":"lieber_freund@mail.ru","name":"login","address":"login","role":"admin"}
]
}
]
