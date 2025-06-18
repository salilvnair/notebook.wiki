```sql

CREATE OR REPLACE FUNCTION is_action_filtered_by_failure_reason (
  p_action_id             NUMBER,
  p_failure_reason_ids    VARCHAR2
) RETURN BOOLEAN IS
  v_count INTEGER := 0;
BEGIN
  -- Check if any failure_reason_id in trans_data matches a filter rule for this action
  SELECT COUNT(*)
  INTO v_count
  FROM (
    SELECT TO_NUMBER(TRIM(REGEXP_SUBSTR(p_failure_reason_ids, '[^,]+', 1, LEVEL))) AS failure_id
    FROM dual
    CONNECT BY LEVEL <= REGEXP_COUNT(p_failure_reason_ids, ',') + 1
  ) trans_failures
  JOIN failure_filter_rules rule
    ON rule.failure_reason_id = trans_failures.failure_id
   AND rule.filtered_action_id = p_action_id
   AND rule.active = 'Y';

  RETURN v_count > 0;
END is_action_filtered_by_failure_reason;
/


IF NOT is_action_filtered_by_failure_reason(rec.action_id, rec.failure_reason_ids) THEN
  PIPE ROW(action_record(rec.action_id, rec.action_text));
END IF;

```