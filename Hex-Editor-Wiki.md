<h1>CTextLabel</h1><br>

* создаёт текстовую надпись<br>
`CTextLabel(HINSTANCE hInstance,HWND ParentWindow,const char *Label,int X, int Y,int Width,int Height);`<br>
	
* вызывается при удалении текстовой надписи<br>
`~CTextLabel(void);`<br>
	
* задает текст текстовой надписи<br>
`void SetTextLabelText(const char *Text);`<br>
	
* возвращает текст текстовой надписи<br>
`char *GetTextLabelText(void);`<br>
	
* задаёт позицию текстовой надписи по кординатам X и Y<br>
`void SetTextLabelPosition(int X,int Y);`<br>
	
* возвращает кординату X позиции текстовой надписи<br>
`int GetTextLabelPositionX(void);`<br>
	
* возвращает кординату Y позиции текстовой надписи<br>
`int GetTextLabelPositionY(void);`<br>
	
* возвращает ширину текстовой надписи<br>
`int GetTextLabelWidth(void);`<br>
	
* возвращает высоту текстовой надписи<br>
`int GetTextLabelHeight(void);`<br>
	
* возвращает окно текстовой надписи<br>
`HWND GetTextLabelWindow(void);`<br>

<h1>CRich</h1><br>

*  создаёт текстовую панель<br>
`CRich(HINSTANCE hInstance,HWND ParentWindow,int X,int Y,int Width,int Height);`<br>
	
*  вызывается при удалении текстовой панели<br>
`~CRich(void);`<br>
	
*  добавляет строку в текстовую панель<br>
`void AddString(const char *Text);`<br>
	
*  возвращает строку с текстовой панели по заданному индексу<br>
`const char *GetString(int Index);`<br>
	
*  задаёт позицию текстовой панели по координатам X и Y<br>
`void SetRichPosition(int X,int Y);`<br>
	
*  возвращает координату X позиции текстовой панели<br>
`int GetRichPositionX(void);`<br>
	
*  возвращает координату Y позиции текстовой панели<br>
`int GetRichPositionY(void);`<br>
	
*  задаёт размер размеры ширины и высоты текстовой панели<br>
`void SetRichSize(int Width,int Height);`<br>
	
*  возвращает ширину текстовой панели<br>
`int GetRichWidth(void);`<br>
	
*  возвращает высоту текстовой панели<br>
`int GetRichHeight(void);`<br>
	
*  возвращает окно текстовой панели<br>
`HWND GetRichWindow(void);`<br>

<h1>CListView</h1><br>

*  создаёт таблицу<br>
`CListView(HINSTANCE hInstance,HWND ParentWindow,int X,int Y,int Width,int Height);`<br>
	
*  вызывается при удалении таблицы<br>
`~CListView(void);`<br>
	
*  добавляет в шапку таблицы категорию<br>
`void AddColumn(const char *Text,int Width,int iSubItem);`<br>
	
*  создаёт строку в таблице<br>
`int CreateRow(int ItemID);`<br>
	
*  добавляет подкатегория указанную строку в указанную категорию<br>
`void AddRow(const char *Text,int RowID,int ItemID);`<br>
	
*  возвращает текст ячейки указанной строки и категории<br>
`char *GetRowText(int RowID,int ItemID);`<br>
	
*  присваивает SelectedRowID RowID<br>
`void OnCLickCallback(int RowID);`<br>
	
*  возвращает SelectedRowID<br>
`int GetSelectedRowID(void);`<br>
	
*  возвращает позицию таблицы по кординате X<br>
`int GetPositionX(void);`<br>
	
*  возвращает позицию таблицы по кординате Y<br>
`int GetPositionY(void);`<br>
	
*  задаёт размер ширины и высоты таблицы<br>
`void SetListViewSize(int Width,int Height);`<br>
	
*  возвращает окно таблицы<br>
`HWND GetListViewWindow(void);`<br>

<h1>CFileStream</h1><br>

*  читает файл<br>
`CFileStream(const char *FilePath);`<br>
	
*  вызывается при удалении<br>
`~CFileStream(void);`<br>
	
*  сохраняет файл<br>
`bool SaveFile(const char *FilePath);`<br>
	
*  задаёт байт данных в массив данных Mem по указанному индексу<br>
`void SetCharByIndex(unsigned char Byte,int Index);`<br>
	
*  возвращяет байт данныс с массива данных Mem по указанному индексу<br>
`unsigned char GetFileByIndex(int Byte);`<br>
	
*  возвращяет массив данных загруженного файла Mem<br>
`unsigned char *GetFile(void);`<br>
	
*  возвращает размер загруженного файла<br>
`int GetFileSize(void);`<br>

<h1>CEdit</h1><br>

*  создаёт текстовую строку<br>
`CEdit(HINSTANCE hInstance,HWND ParentWindow,int cHeight,const char *Text,int X,int Y,int Width,int Height,int CharLimit,int cEditID,long Flag);`<br>
	
*  вызывается при удалении текстовой строки<br>
`~CEdit(void);`<br>

*  задаёт текст текстовой строки<br>
`void SetEditText(const char *Text);`<br>
	
*  возвращает текст с текстовой строки<br>
`char *GetEditText(void);`<br>
	
*  задаёт позицию текстовой строки по кординатам X и Y<br>
`void SetEditPosition(int X,int y);`<br>
	
*  возвращает кординату X позиции текстовой строки<br>
`int GetEditPositionX(void);`<br>
	
*  возвращает кординату Y позиции текстовой строки<br>
`int GetEditPositionY(void);`<br>
	
*  задаёт размер размеры ширины и высоты текстовой строки<br>
`void SetEditSize(int Width,int Height);`<br>
	
*  возвращает ширину текстовой строки<br>
`int GetEditWidth(void);`<br>
	
*  возвращает высоту текстовой строки<br>
`int GetEditHeight(void);`<br>
	
*  возвращает кол-во символов в текстовой строке<br>
`int GetEditTextSize(void);`<br>
	
*  возвращает окно текстовой строки<br>
`HWND GetEditWindow(void);`<br>

<h1>CButton</h1><br>

*  создает кнопку<br>
`CButton(HINSTANCE hInstance,HWND ParentWindow,int X,int Y,int Width,int Height,const char *Title,unsigned long ButtonID);`<br>
	
*  вызывается при удалении кнопки<br>
`~CButton(void);`<br>
	
*  возвращяет ID кнопки
`int GetButtonID(void);`
	
*  задаёт кнопки позицию по кординатам X и Y<br>
`void SetButtonPosition(int X,int Y);`<br>
	
*  возвращает позицию кнопки по кординате X<br>
`int GetButtonPositionX(void);`<br>
	
*  возвращает позицию кнопки по кординате Y<br>
`int GetButtonPositionY(void);`<br>
	
*  задаёт размер размеры ширины и высоты кнопки<br>
`void SetButtonSize(int Width,int Height);`<br>
	
*  возвращает ширину кнопки<br>
`int GetButtonWidth(void);`<br>
	
*  возвращает высоту кнопки<br>
`int GetButtonHeight(void);`<br>
	
*  возвращает окно кнопки<br>
`HWND GetButtonWindow(void);`<br>