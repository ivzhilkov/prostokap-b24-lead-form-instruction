# Инструкция для разработчика сайта: заявка с сайта в лид Битрикс24

## Задача

При успешной отправке формы заказа на сайте нужно создать новый лид в Битрикс24.

Официальный метод Битрикс24: [`crm.lead.add`](https://apidocs.bitrix24.ru/api-reference/crm/leads/crm-lead-add.html).

## Важно про вебхук

Вебхук Битрикс24 содержит секретный токен. Его нельзя размещать в публичном репозитории, HTML, JS-файлах фронтенда или отдавать в браузер.

Запрос в Битрикс24 должен уходить с backend сайта или serverless-функции.

URL хранить в переменной окружения:

```env
BITRIX24_WEBHOOK_URL=https://prostokap.bitrix24.ru/rest/8/<WEBHOOK_TOKEN>/crm.lead.add.json
```

Реальный токен владелец проекта передаст отдельно приватно.

## Данные из формы

С формы нужно забрать такие значения:

| Поле формы | Пример |
| --- | --- |
| Тип стакана | Двухслойные |
| Объем стакана | 250 мл |
| Печать | Матовый |
| Город доставки | Москва |
| Тираж | 28 000 |
| Email | client@example.com |
| Телефон | +7 900 000-00-00 |
| Способ связи | Телефон / WhatsApp / Telegram |

Email и телефон нужно передавать в родные поля Битрикс24. Все остальные данные, включая email и телефон для удобства чтения, нужно продублировать простым текстом в комментарий лида.

## Формат запроса в Битрикс24

Метод: `POST`

URL:

```text
https://prostokap.bitrix24.ru/rest/8/<WEBHOOK_TOKEN>/crm.lead.add.json
```

Заголовки:

```http
Content-Type: application/json
Accept: application/json
```

Тело запроса:

```json
{
  "fields": {
    "TITLE": "Заявка с сайта Prostokap",
    "SOURCE_ID": "WEB",
    "STATUS_ID": "NEW",
    "COMMENTS": "Новая заявка с сайта Prostokap\n\nТип стакана: Двухслойные\nОбъем: 250 мл\nПечать: Матовый\nГород доставки: Москва\nТираж: 28 000\nСпособ связи: Телефон\nEmail: client@example.com\nТелефон: +7 900 000-00-00",
    "EMAIL": [
      {
        "VALUE": "client@example.com",
        "VALUE_TYPE": "WORK"
      }
    ],
    "PHONE": [
      {
        "VALUE": "+7 900 000-00-00",
        "VALUE_TYPE": "WORK"
      }
    ]
  },
  "params": {
    "REGISTER_SONET_EVENT": "Y"
  }
}
```

Если email или телефон не заполнены, лучше не отправлять пустое значение в соответствующем массиве. Но на форме эти поля желательно сделать обязательными.

## Пример backend-кода на Node.js

```js
function buildLeadPayload(form) {
  const comments = [
    'Новая заявка с сайта Prostokap',
    '',
    `Тип стакана: ${form.cupType || '-'}`,
    `Объем: ${form.volume || '-'}`,
    `Печать: ${form.print || '-'}`,
    `Город доставки: ${form.city || '-'}`,
    `Тираж: ${form.quantity || '-'}`,
    `Способ связи: ${form.contactMethod || '-'}`,
    `Email: ${form.email || '-'}`,
    `Телефон: ${form.phone || '-'}`
  ].join('\n');

  return {
    fields: {
      TITLE: 'Заявка с сайта Prostokap',
      SOURCE_ID: 'WEB',
      STATUS_ID: 'NEW',
      COMMENTS: comments,
      EMAIL: form.email
        ? [{ VALUE: form.email, VALUE_TYPE: 'WORK' }]
        : [],
      PHONE: form.phone
        ? [{ VALUE: form.phone, VALUE_TYPE: 'WORK' }]
        : []
    },
    params: {
      REGISTER_SONET_EVENT: 'Y'
    }
  };
}

app.post('/api/order', async (req, res) => {
  const payload = buildLeadPayload(req.body);

  const response = await fetch(process.env.BITRIX24_WEBHOOK_URL, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Accept: 'application/json'
    },
    body: JSON.stringify(payload)
  });

  const data = await response.json();

  if (!response.ok || data.error) {
    console.error('Bitrix24 lead create error:', data);
    return res.status(502).json({ ok: false, error: 'bitrix24_error' });
  }

  return res.json({ ok: true, leadId: data.result });
});
```

## Проверка

1. Отправить тестовую заявку с сайта.
2. В Битрикс24 должен появиться новый лид с названием `Заявка с сайта Prostokap`.
3. В родном поле `Телефон` должен быть телефон из формы.
4. В родном поле `Email` должен быть email из формы.
5. В поле `Комментарий` должны быть все данные заявки простым текстом:
   - тип стакана;
   - объем;
   - печать;
   - город доставки;
   - тираж;
   - способ связи;
   - email;
   - телефон.
6. В исходном коде страницы и в browser network не должен светиться полный URL вебхука с токеном.

## Что считается готовым

Интеграция готова, когда после каждой успешной отправки формы создается лид в Битрикс24, а пользователь сайта видит обычное сообщение об успешной отправке заявки.
