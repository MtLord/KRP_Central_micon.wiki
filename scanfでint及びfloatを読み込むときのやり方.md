マイコンでは通信で文字しか送れないためscanfで数値を文字として受け取った後にsscanfでfloat型に変換して使う。
 `float a = 0.0;//float型の変数を宣言　scanfで読み取った値を格納する`
  `char str[8];//scanfの返り値が入る`
 ` /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
    /* USER CODE END WHILE */
	  scanf( "%s",str );
	 sscanf(str,"%f",&a);
	  printf( "\r\n input a = %f\r\n", a );
    /* USER CODE BEGIN 3 */
  }`