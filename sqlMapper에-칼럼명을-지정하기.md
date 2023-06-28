[참고한 사이트](https://mine-it-record.tistory.com/300)

원래 쓰려던 쿼리:
select * from ACTIVITY  where seller_id = 'seller01' and act_name like '%에버랜드%';

DAOimpl에서 가져왔다
@Override
public List<ActivityVO> searchList(String seller_id, String searchKey, String searchWord) {

	Map<String, String> map = new HashMap<String, String>();
	map.put("searchWord", "%"+searchWord+"%");
	map.put("searchKey", searchKey);
	map.put("seller_id", seller_id);
	log.info(map.toString());
	return sqlSession.selectList("ACT_SEARCH_LIST", map);

}


sqlMapper.xml

`<select id="ACT_SEARCH_LIST" resultType="test.com.git.activity.model.ActivityVO">
	select * from ACTIVITY where seller_id = #{seller_id} and ${searchKey} like #{searchWord}
</select>
`

기존에 쓰던 #{}는 변수명으로 쓰면 되고
${}는 칼럼명을 지정해줄때 쓰면 될것 같다..