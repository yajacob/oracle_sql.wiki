/* Current slow code */

UPDATE sale A
	SET (amt, vat) = (SELECT CASE WHEN b.gubun = '1' then
			100
		ELSE 
			200 
		END amt_01,
		CASE WHEN b.gubun = '1' then
			10
		ELSE 
			20 
		END vat_01
	FROM saler B
	WHERE a.sale_date = b.sale_date
	AND a.sale_seq = b.sale_seq)
								 


/* New code */
UPDATE (
 SELECT CASE WHEN b.gubun='1' then 100
             else 200
        END amt_01,
        CASE WHEN b.gubun='1' then 10
             else 20
        END vat_01,
        a.amt,
        a.vat
   FROM saler b, sale a
  WHERE a.sale_date = b.sale_date
    AND a.sale_seq  = b.sale_seq
   )
SET amt = amt_01,
    vat = vat_01
    
    
If you have an error like ...
ORA-01779: cannot modify a column which maps to a non key-preserved table

Then, you may need the following hint
/*+ bypass_ujvc */
 
