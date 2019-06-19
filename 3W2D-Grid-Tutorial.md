## RealGrid의 생성 순서

```js
var gridView;  // data view 영역
var dataProvider; // data field 영역
	
$(function() {
	RealGridJS.setRootContext("/realgrid/"); //리얼그리드의 루트폴더를 지정해야한다( assets )
	setupGridJs("gridView", "100%", "800"); //페이지 로드하면서 셋업
});

function setupGridJs(id, width, height) {
	$("#" + id).css({
		"width" : width,
		"height" : height
	});
	gridView = new RealGridJS.GridView(id); //해당 엘리먼트id에 그리드뷰 맵핑.
	dataProvider = new RealGridJS.LocalDataProvider(); //그리드뷰를 위한 지역메모리 data provider
	gridView.setDataSource(dataProvider); // 그리드에 dataProvider 연결.
		
	setFields(dataProvider); // 필드선언 -> dataProvider.setFields(fieldData);
	setColumns(gridView); // 컬럼선언 -> gridView.setColumns(columns);
	setOption(gridView); // 그리드 기타 설정해줄것들 선언,
	
	loadData(dataProvider); // ajax로 success return 값으로 Json데이터 받아와서  dataProvider.fillJsonData(data); (영역 채워서)
};
	
function setFields(provider) {
	var fields = [ {
	        fieldName : "USER_CODE"
	}, {
	        fieldName : "USER_NAME"
	}, {
		fieldName : "HP_NO"
	}, {
		fieldName : "JOIN_DATE"
	}, {
		fieldName : "EMAIL"
	} ];
	if (provider == dataProvider)
		provider.setFields(fields);
}

function setColumns(grid) {
	var columns = [{
		fieldName : "USER_CODE",
		width : 50,
		header : { text : "코드" },
		styles : { textAlignment : "center" }
		}, {
		fieldName : "USER_NAME",
		width : 80,
		header : { text : "사원 이름" },
		styles : { textAlignment : "near" }
		}, {
		fieldName : "HP_NO",
		width : 80,
		header : { text : "휴대폰" },
		styles : { textAlignment : "near" }
		}, {
		fieldName : "JOIN_DATE",
		width : 80,
		header : { text : "입사일자" },
		styles : { textAlignment : "center" }
		}, {
		fieldName : "EMAIL",
		width : 110,
		header : { text : "이메일" },
		styles : { textAlignment : "center" }
		}];

		if (grid == gridView) grid.setColumns(columns);
}
	
function setOption(grid){
	grid.setDisplayOptions({fitStyle:"evenFill"});
	grid.setIndicator({visible:true});
}
	
function loadData(provider){
	$.ajax({
		type:"post",
		dataType:"json",
		url:"/getJson",
		success : function(data){
			console.log(data);
			provider.fillJsonData(data);
				
		},
		error:function(xhr,status,err){
			alert(err);
		}
	});
}
```

