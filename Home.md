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