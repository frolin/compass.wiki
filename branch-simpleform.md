Сделаны такие изменениея
добавлен simpleform
less
botstrap 
Переделаны все вьюхи 
for file in app/views/devise/**/*.erb; do erb2slim $file ${file%erb}slim && rm $file; done
закрыт сайт от неавторизированых ползователей
