![Илья Лапшов · AI-агенты для бизнеса](assets/profile-header.png)

<a href="https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522workshop-product%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.avtostudio.io%252Fproduct%252Fmcp%2522%252C%2522headers%2522%253A%257B%2522Authorization%2522%253A%2522Bearer%2520%2524%257Binput%253Aworkshop-product-key%257D%2522%257D%252C%2522inputs%2522%253A%255B%257B%2522id%2522%253A%2522workshop-product-key%2522%252C%2522type%2522%253A%2522promptString%2522%252C%2522description%2522%253A%2522Personal%2520MCP%2520key%253A%2520product%2522%252C%2522password%2522%253Atrue%257D%255D%257D"><picture><source media="(min-width: 1280px)" srcset="https://raw.githubusercontent.com/ilya-lapshow/ilya-lapshow/main/assets/mcp-product.png 2x"><source media="(min-width: 1024px)" srcset="https://raw.githubusercontent.com/ilya-lapshow/ilya-lapshow/main/assets/mcp-product.png 3x"><source media="(min-width: 768px)" srcset="https://raw.githubusercontent.com/ilya-lapshow/ilya-lapshow/main/assets/mcp-product.png 4x"><img src="assets/mcp-product.png" alt="Создай мне продукт · подключение через MCP"></picture></a>
<a href="https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522workshop-agent%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.avtostudio.io%252Fagent%252Fmcp%2522%252C%2522headers%2522%253A%257B%2522Authorization%2522%253A%2522Bearer%2520%2524%257Binput%253Aworkshop-agent-key%257D%2522%257D%252C%2522inputs%2522%253A%255B%257B%2522id%2522%253A%2522workshop-agent-key%2522%252C%2522type%2522%253A%2522promptString%2522%252C%2522description%2522%253A%2522Personal%2520MCP%2520key%253A%2520agent%2522%252C%2522password%2522%253Atrue%257D%255D%257D"><picture><source media="(min-width: 1280px)" srcset="https://raw.githubusercontent.com/ilya-lapshow/ilya-lapshow/main/assets/mcp-agent.png 2x"><source media="(min-width: 1024px)" srcset="https://raw.githubusercontent.com/ilya-lapshow/ilya-lapshow/main/assets/mcp-agent.png 3x"><source media="(min-width: 768px)" srcset="https://raw.githubusercontent.com/ilya-lapshow/ilya-lapshow/main/assets/mcp-agent.png 4x"><img src="assets/mcp-agent.png" alt="Создай мне агента · подключение через MCP"></picture></a>

Карточки открывают подключение в **VS Code**. Для другого клиента: [продукт](https://github.com/ilya-lapshow/ai-workshop-mcp/blob/main/guides/product.md#подключение) · [агент](https://github.com/ilya-lapshow/ai-workshop-mcp/blob/main/guides/agents.md#подключение).

После разговора с клиентом нужно вспомнить, что пообещала каждая сторона и когда пора вернуться к вопросу. Создаю агентов, которые находят эти договорённости в переписке.

<a href="https://ilya-lapshow.github.io/boost-wrapped/"><picture><source media="(min-width: 1280px)" srcset="https://raw.githubusercontent.com/ilya-lapshow/ilya-lapshow/main/assets/boost-wrapped.png 2x"><source media="(min-width: 1024px)" srcset="https://raw.githubusercontent.com/ilya-lapshow/ilya-lapshow/main/assets/boost-wrapped.png 3x"><source media="(min-width: 768px)" srcset="https://raw.githubusercontent.com/ilya-lapshow/ilya-lapshow/main/assets/boost-wrapped.png 4x"><img src="assets/boost-wrapped.png" alt="Boost Wrapped · открыть интерактивное демо"></picture></a>
<a href="#chat-test"><picture><source media="(min-width: 1280px)" srcset="https://raw.githubusercontent.com/ilya-lapshow/ilya-lapshow/main/assets/mini-test.png 2x"><source media="(min-width: 1024px)" srcset="https://raw.githubusercontent.com/ilya-lapshow/ilya-lapshow/main/assets/mini-test.png 3x"><source media="(min-width: 768px)" srcset="https://raw.githubusercontent.com/ilya-lapshow/ilya-lapshow/main/assets/mini-test.png 4x"><img src="assets/mini-test.png" alt="Мини-тест · разобрать переписку"></picture></a>

[Открыть демо](https://ilya-lapshow.github.io/boost-wrapped/) · [Пройти мини-тест](#chat-test) · [Скачать HTML](https://github.com/ilya-lapshow/boost-wrapped/raw/refs/heads/main/index.html)

<a name="chat-test"></a>

### 🔎 Сможешь разобрать переписку как агент?

> **Менеджер** · Пришлю договор в пятницу.  
> **Клиент** · Хорошо. Я уточню реквизиты.

Здесь два обещания. У какого из них есть срок?

<details>
<summary>Сверить разбор с агентом</summary>

| Кто | Что обещал | Когда |
| --- | --- | --- |
| Менеджер | Прислать договор | В пятницу |
| Клиент | Уточнить реквизиты | Срок не указан |

Пятницу легко приписать обеим задачам. На таких примерах я проверяю, связывает ли агент срок с тем, кто его назвал.

</details>

## Boost Wrapped

[![Первый экран Boost Wrapped. Илья собрал команду из четырёх AI-сотрудников за неделю.](assets/boost-wrapped-preview.png)](https://ilya-lapshow.github.io/boost-wrapped/)

Итоги моей недели на интенсиве «Собери свою AI-команду» в одном интерактивном экране. Его можно посмотреть в браузере или скачать одним HTML-файлом.

[Посмотреть исходный код](https://github.com/ilya-lapshow/boost-wrapped)
