# MEMO
* -[x] ecas pm mailer 에서, 하루의 시간에 모든 설비가 올라와야 현재의 로직이 맞음. 즉 insert 가 특정 주기마다 모든 설비의 pm 상태를 찍어주어야 함. 만약 상태변화 할 때만 기록하는 로직이라면, equipment_status.json 을 merge 해서 다루어야 함. 현재는 항상 새로 쓰고 있음.
