# Модуль обратной связи

За обратную связь отвечают модель `FeedbackRequest` и отправщик почты `FeedbackMailer`.

Для просмотра запросов обратной связи требуется привилегия `feedback_manager`.

Основная форма находится в `app/views/feedback_requests/_form.html.erb`. Можно включать этот шаблон сразу в нескольких местах, главное при этом не забывать передавать разные идентификаторы формы:

```ruby
render partial: 'feedback_requests/form' # form_id == 'feedback_request-form'
render partial: 'feedback_requests/form', locals: { form_id: 'top-feedback-request-form' }
```

Внутри шаблона используется переменная `entity`, где ожидается экземпляр `FeedbackRequest`. Можно передать его через locals, а если этого не сделать, будет создан новый экземпляр.

Если не нужно выводить определённые части (телефон, email, или комментарий), их можно отключить, передав соответствующие флаги через `locals`:

```ruby
render(
  partial: 'feedback_requests/form', 
  locals: {
    hide_email: 1,
    hide_phone: 1,
    hide_comment: 1 
  }
)
```

Что именно передавать, роли не играет, лишь бы это было truthy-значение.

Сама отправка осуществляется через JS в `biovision.js`. В случае успешной отправки прячется элемент с классами `fields` и `buttons` и показывается элемент с классом `result` (это всё делается через добавление/удаление класса hidden).