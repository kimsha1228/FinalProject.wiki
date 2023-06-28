셀러당 하나의 상품 제목만 사용할수 있다 가정하고(seller_id와 act_name 묶어서 유니크)

중복된 상품제목을 insert 했을때 예외처리

@ExceptionHandler(DuplicateKeyException.class)
public String insertActOK_exception() {
	log.info("제목이 중복된다 DuplicateKeyException");
	return "activity/insertAct";
}


[참고한 사이트](https://bepoz-study-diary.tistory.com/41)