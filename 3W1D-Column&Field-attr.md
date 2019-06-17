## RealGrid column, field attribute

- **name**
  - Type : String
  - Default : null
  - 컬럼의 이름을 지정. 그리드 내에서 유일한 이름이여야 한다. 

- **tag**
  - Type : String
  - Default : true
  - 이름과 다르게 지정하지 않아도 되고 중복되어도 상관없다. 컬럼들을 업무 요구에 따라 분류할 때 사용.
  - columnByTag / columnsByTag 로 이 값과 관련된 컬럼들을 찾을 수 있다.

- **width**
  - Type : Number
  - Default : 100 (숫자만씀, 픽셀단위)

- **fillWidth / fillHeight**
  - Type : Number
  - Default : 0 (컬럼 그룹에서 폭,높이 를 비율로 지정. %)

- **fieldName**
  - Type : String
  - Default : null
  - 컬럼이 표시하는 DataField의 이름을 지정한다. 존재하지 않으면 해당컬럼의 셀은 아무것도 표시되지 않는다.

- **editable**
  - Type : Boolean
  - Default : true
  - true면 readOnly 설정과 상관없이 셀에 편집기를 표시할 수 있다. 

- **readOnly**
  - Type : Boolean
  - Default : false
  - 이 컬럼 셀들의 값을 사용자가 수정할 수 있게 할 것인 지를 지정한다. true로 설정하면 편집기가 표시되도 값을 입력할 수 없다.

- **movable**
  - Type: Boolean 
  - Default: true 
  - true로 지정하면 사용자 컬럼 헤더를 마우스로 드래깅해서 컬럼의 위치를 변경할 수 있다. 현재 같은 컬럼 그룹내에서만 이동이 가능하다. 최상위 컬럼이나 그룹은 최상위 레벨에서만 이동 가능하다.

- **sortable**
  - Type: Boolean 
  - Default: true 
  - 헤더에 sort handle을 표시하고, 사용자가 그 handle을 클릭해서 컬럼 셀들을 정렬할 수 있도록 할 것인 지를 지정한다.

- **header**
  - Type: [ColumnHeader]http://help.realgrid.com/api/types/ColumnHeader/)
  - Default : null
  - 이 컬럼의 헤더 영역과 관련된 속성들을 지정한다. 

- **footer**
  - Type: [ColumnFooter](http://help.realgrid.com/api/types/ColumnFooter/)
  - Default : null
  
- **editor**
  - Type: [CellEditor](http://help.realgrid.com/api/types/CellEditor/)
  - Default: null 
  - 컬럼 데이터셀들의 값을 입력하는 CellEditor의 종류를 지정한다

- **renderer**
  - Type: [CellRenderer](http://help.realgrid.com/api/types/CellRenderer/)
  - Default: null 
  - 컬럼 데이터셀들의 값을 rendering하는 CellRenderer의 종류를 지정한다.

- **styles**
  - Type: Object 
  - Default: null 
  - 컬럼 데이터셀들에게 적용할 스타일들을 지정한다.