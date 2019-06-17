## Grid Component
- **Indicator**
  - 그리드 가장 왼쪽의 수직영역으로 데이터의 행번호를 표시하기 위한 용도. 
  - setIndicator() / getIndicator()
```js
<script>
  // visible : 인디케이터 영역을 표시여부를 지정합니다. 
 gridView.setIndicator({
   visible:false //행번호컬럼의 사용(표시) 여부. 

   displayValue:'none' // visible:false는 컬럼영역이 아예 없어지지만, 이건 표시만 없애줌. 
   displayValue:'index' // index:1부터 시작하여 순서대로(정렬무관 1부터)
   displayValue:'row' // row:Row의 고유번호를 표시합니다.(정렬순서 섞임)
   
   zeroBase:true // (인디케이터는 기본적으로 1부터시작함) 0부터 시작하고자 할때 사용한다.
   
   headText:"head", // 컬럼명Area (#, 번호, 순번....)
   footText:"foot~",
   headImageUrl:null, //head 영역에 표시할 이미지의 Url을 지정한다.
   footImageUrl:"/resources/image/arrow.gif" 
 })
</script>
```

- **StateBar**
  - 상태바는 행의 상태(RowState) 를 표시하는 수직 바 입니다.
  - 행의 상태는 create, updated, createAndDeleted, deleted, none 5가지가 존재 합니다.
  - setStateBar() / getStateBar()
```js
<script>
 gridView.setStateBar({
   visible:false //표시 여부.
   
   // 사용자임의의 text나 제공되는 default(아이콘)으로 표시할지 
   mark:"text",
   stateTexts: {
      created:"C",
      updated:"U",
      deleted:"D",
      createAndDeleted:"X"
   }
   mark:"default" // or

   // 상태별 배경색을 지정할 수 있다.
   mark:"text",
   style:{font:"나눔고딕"},
   stateStyles:{
      "updated":{"background":"#000223",font:"배민도현체"},
      "created":{"background":"#000223",font:"배민도현체"}
   }
 })

// 5가지 상태에대한 변경이 필요할 때, 
 var curr = gridView.getCurrent();
 var rowState = $('').val()  // 사용자에의해 선택되는 5가지 상태에따른 값을 지정한다.
 dataProvider.setRowState(curr.dataRow, rowState);
</script>
```

- **CheckBar**
  - 체크바는 그리드의 특정 행을 선택(다중선택)하기 위해 사용합니다. 
  - setCheckBar() / getCheckBar()
```js
<script>
  gridView.setCheckBar({
    visible:false
 
  // 다중선택 또는 단일선택 기능.
    exclusive:true //하나의 행만 체크
    
  // 헤드영역에 V표시 여부를 지정, 헤드의V 클릭이벤트는 전체선택 기능을 활성화한다.
    showAll:true //헤드에 V표시 설정.

  // checkItem(), checkRow, checkItems, checkRows, checkAll()
    gridView.checkItem(0,true); // 0행 하나 체크 (false는 체크해제)
    gridView.checkRow(0,true); // 고유인덱스를 체크해줌.

    gridView.checkItems([1,2], true); // 1,2행 다중체크해줌.

  })
</script>
```
- **ContextMenu**
  - 컨텍스트메뉴는 오른쪽버튼을 눌렀을 때 표시되는 메뉴.
  - setContextMenu() / getContextMenu()

```js
<script>
  gridView.setContextMenu([{
        label: "Menu1"
    }, {
        label: "Menu2"
    }, {
        label: "-" // menu separator를 삽입합니다.
    }, {
        label: "ExcelExport"

    // 
  }]);

  gridView.onContextMenuPopup = function (grid, x, y, elementName) {
  // 헤더셀 오른쪽클릭 팝업 막기.
  return elementName != "HeaderCell";
  }

  // 컨텍스트 메뉴 클릭시 발생하는 콜백함수
  gridView.onContextMenuItemClicked = function (grid, label, index) {
    alert("Context menu가 클릭됐습니다: " + label.label + "\n" + JSON.stringify(index));
    if (label.label == "ExcelExport") {
        grid.exportGrid({
            type: "excel",
            target: "local"
        });
    };
  };
</script>
<script>
  // 헤더와 데이터 셀 영역의 다른 메뉴와 동작들에 대한 예. 
var toggle = false;
function setContextMenu(grid) {
   grid.onContextMenuItemClicked = function (grid, data, index) {
       if (data.tag == 'excel') {
           grid.exportGrid({
               type: "excel",
               target: "local",
               fileName: "gridExportSample.xlsx"
           });
       } else if (data.tag == 'filter' && index.column) {
           createColumnFilter(grid, index.column);
       } else if (data.tag == 'visibleTrue') {
           var columns = grid.getColumns();

           for (var i in columns) {
               grid.setColumnProperty(columns[i].name, "visible", true);
           }
           toggle = false;
           setHeaderCellContextMenu(grid, toggle);
       } else if (data.tag == 'visibleFalse') {
           grid.setColumnProperty(index.column, "visible", false);

           toggle = true;
           setHeaderCellContextMenu(grid, toggle);
       } else if (data.tag == 'fixedCol') {
           var count = grid.getColumnProperty(index.column, "displayIndex") + 1;
           grid.setFixedOptions({ colCount: count });
       } else if (data.tag == 'fixedRow') {
           var count = index.itemIndex + 1;
           grid.setFixedOptions({ rowCount: count });
       } else if (data.tag == 'fixedCancel') {
           grid.setFixedOptions({ colCount: 0, rowCount: 0 });
       };
   }

   grid.onContextMenuPopup = function (grid, x, y, elementName) {
       if (elementName == 'HeaderCell') {
           setHeaderCellContextMenu(grid, toggle);
       } else if (elementName == 'DataCell') {
           setDataCellContextMenu(grid);
       } else {
           return false;
       }
   };

   setDataCellContextMenu(grid);
}

function setHeaderCellContextMenu(grid, val) {
   var contextMenu = [{
       label: '엑셀 내보내기',
       tag: 'excel'
   }, {
       label: '필터 만들기',
       tag: 'filter'
   }, {
       label: "-"
   }, {
       label: '컬럼 숨기기',
       tag: 'visibleFalse'
   }, {
       label: '컬럼 모두 보이기',
       tag: 'visibleTrue',
       enabled: val
   }];

   grid.setContextMenu(contextMenu);
}

function setDataCellContextMenu(grid) {
   var contextMenu = [{
       label: '엑셀 내보내기',
       tag: 'excel'
   }, {
       label: "-"
   }, {
       label: '열 고정',
       tag: 'fixedCol'
   }, {
       label: '행 고정',
       tag: 'fixedRow'
   }, {
       label: '고정 취소',
       tag: 'fixedCancel'
   }];

   grid.setContextMenu(contextMenu);
}

function setHeaderCellContextMenu(grid, val) {
   var contextMenu = [{
       label: '엑셀 내보내기',
       tag: 'excel'
   }, {
       label: '필터 만들기',
       tag: 'filter'
   }, {
       label: "-"
   }, {
       label: '컬럼 숨기기',
       tag: 'visibleFalse'
   }, {
       label: '컬럼 모두 보이기',
       tag: 'visibleTrue',
       enabled: val
   }];

   grid.setContextMenu(contextMenu);
}

function setDataCellContextMenu(grid) {
   var contextMenu = [{
       label: '엑셀 내보내기',
       tag: 'excel'
   }, {
       label: "-"
   }, {
       label: '열 고정',
       tag: 'fixedCol'
   }, {
       label: '행 고정',
       tag: 'fixedRow'
   }, {
       label: '고정 취소',
       tag: 'fixedCancel'
   }];

   grid.setContextMenu(contextMenu);
}

function createColumnFilter(grid, colName) {
    var fieldName = grid.getColumnProperty(colName, "fieldName");
    var distinctValues = dataProvider.getDistinctValues(fieldName);
    var filters = [];

    for (var i = 0; i < distinctValues.length; i++) {
        filters.push({ name: distinctValues[i], criteria: "value = " + "'" + distinctValues[i] + "'" });
    }

    gridView.setColumnFilters(colName, filters);
}

setContextMenu(gridView);
</script>
```

- **toast**
  - 대량 데이터셋의경우 수 초 이상이 요구될 수 있다. 때에 따라 상태메시지를 표현해주는 기능. 
```js
<script>
  gridView.setOptions({
  sorting: {
    toast: {
      visible: true,
      message: "정렬 중입니다..."
    }
  },
  filtering: {
    toast: {
      visible: true,
      message: "필터링 중입니다..."
    }
  },
  grouping: {
    toast: {
      visible: true,
      message: "그룹핑 중입니다..."
    }
  }
});
</script>
```
- **FixedOptions**
  - 그리드 최상위 컬럼 중 왼쪽이나 오른쪽부터 하나 이상의 컬럼/행 을 고정시킬 수 있다.
```js
<script>
gridView.setFixedOptions({
  colCount:2 //왼쪽 열 고정
  rightColCount:1  //오른쪽 열 고정
  rowCount:2 // 최상위 하나이상의 행(고유인덱스)을 고정시킨다.
})
</script>
```

- **SelectOptions**
  - 그리드의 선택 영역을 다양한 방법으로 지정할 수 있다.
```js
<script>
  gridView.setSelectOptions({ 
    style:'block' // 선택영역 블럭.
    style:'rows' // 선택영역 row.
    style:'columns' // 수직(컬럼) 선택영역
    style:'singleRow' //하나의 row 선택만 된다.
    style:'singleColumn' // 하나의 컬럼만 된다.
    style:'none'  //선택영역을 아무것도 지정할 수 없다. 

  })
</script>
```