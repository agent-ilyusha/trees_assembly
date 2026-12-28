## Датасет и источник
* **Название:** Ultimate Games Dataset (15K Games | 43 Features)
* **Источник:** [Kaggle — Ultimate Games Dataset](https://www.kaggle.com/datasets/rudrakumargupta/ultimate-games-dataset-15k-games-43-features)
* **Лицензия:** MIT
* **Примечание по данным:** сам файл датасета в репозиторий не добавляется (папка `data/` указана в `.gitignore`) — для воспроизведения скачайте его с официального источника одним из способов ниже.

### Как получить датасет
1. **Через Kaggle CLI:**
   Установите `kaggle`, поместите токен `kaggle.json` из настроек аккаунта Kaggle в `~/.kaggle/kaggle.json` (на Linux/macOS) или `C:\Users\<ИмяПользователя>\.kaggle\kaggle.json` (на Windows) и выполните:
   ```bash
   kaggle datasets download -d rudrakumargupta/ultimate-games-dataset-15k-games-43-features -p ./data --unzip
2. **Через python:**
    ```python
    import kagglehub
    dataset_path = kagglehub.dataset_download(
        "rudrakumargupta/ultimate-games-dataset-15k-games-43-features"
    )
    ```
3. **В ручную:**

    ![alt text](image.png)
