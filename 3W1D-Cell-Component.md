### 같은 값의 셀 생략하기
- **equalBlank**
  - 기초적인 셀 병합 효과. 
  - 컬럼의 equalBlank 속성을 true로 지정하면, 바로 직전 행의 값과 일치하는 셀은 그리지 않고 비웁니다.
```js
var columns = [{
...
},{
  name: "CustomerID",
  fieldName: "CustomerID",
  type: "data",
  width: "130",
  equalBlank: true,
  styles: {
    textAlignment: "center"
  },
  header: {
    text: "Customer ID"
  }
},{
...
}];
grid.setColumns(columns);

// 지정한 컬럼 같은 cell 병합
gridView.setColumnProperty("CustomerID(컬럼명)", "equalBlank", true);
```

- **정규식 표현**
  - 자바스크립트의 String.replace함수를 그대로 사용한 기능입니다.
```js
// displayReplace에 대체문자열 사용
gridView.setColumnProperty("userid","displayRegExp",/^([a-z0-9]{3})(a-z0-9)+$/)
gridView.setColumnProperty("userid","displayReplace", "$1***")

// 컬럼 마스킹 처리
gridView.setColumnProperty("email","displayRegExp", /^([a-zA-Z0-9._%+-]+)(@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,4})$/)
gridView.setColumnProperty("email","displayReplace", function (match, p1, p2, offset, string) {
  return p1.substring(0, 2) + "****" + p2;

//정규식을 활용한 컬럼 생성.
var columns = [{
    "fieldName": "phone",
    "width": 120,
    "header": { "text": "전화번호" },
    "styles": {
        "textAlignment": "near",
        "font": "arial",
        "background": "#ffffff99"
    },
    "displayRegExp": /^([0-9]+)\(([0-9]+)\)([0-9]{3})([0-9]{4})$/, 
    "displayReplace": "$1-$2-$3-$4"
}];

gridView.setColumns(columns);
})
```

- **컬럼 툴팁**
  - 컬럼의 헤더 및 데이터 영역에서 마우스 hover시. 툴팁을 표시할 수 있습니다.
```js
gridView.setHeader({showTooltip: true}) // 헤더(컬럼) 툴팁 사용표시. 
gridView.setColumnProperty("해당컬럼", "header", {showTooltip:false}) //특정 컬럼 툴팁 표시 해제.

//onShowTooltip 이벤트는 데이터셀의 툴팁이 표시될 때 발생하는 콜백 함수.
gridView.onShowTooltip = function (grid, index, value) {
    var column = index.column;
    var itemIndex = index.itemIndex;
     
    var tooltip = value;
    if (column == "OrderID") {
        tooltip = "No: " + value +
            "\r\nSales Emp: " + grid.getValue(itemIndex, "EmployeeID") +
            "\r\nProduct:" + grid.getValue(itemIndex, "ProductName") +
            "\r\nQty:" + grid.getValue(itemIndex, "Quantity");
    } else if (column == "CustomerID") {
        tooltip = "Id: " + value +
            "\r\nName: " + grid.getValue(itemIndex, "CompanyName") +
            "\r\nPhone:" + grid.getValue(itemIndex, "Phone");
    } else if (column == "ShipVia") {
        tooltip = "ShipVia: " + value +
            "\r\nShip Name: " + grid.getValue(itemIndex, "ShipName") +
            "(" + grid.getValue(itemIndex, "ShipAddress") +  " " +
                  grid.getValue(itemIndex, "ShipCity") + " " +
                  grid.getValue(itemIndex, "ShipCountry") +  ")" +
            "\r\nFreight:" + grid.getValue(itemIndex, "Freight");
    }
    return tooltip;
}
```
