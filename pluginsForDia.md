### Анализ кода dia_rotate.py

Модуль API для расширений:

    import dia

Класс - код диалогового окна, получающий данные от пользователя и производящий действия по срабатыванию контролов:

    class CRotateDialog :

"Точка входа" 

    def rotate_cb(data, flags) :
        dlg = CRotateDialog(dia.active_display().diagram, data)

Регистрация кода обработки действия:

    dia.register_action ("ObjectsSimplerotation", "Simple Rotation",
		         "/DisplayMenu/Objects/ObjectsExtensionStart",
		         rotate_cb)