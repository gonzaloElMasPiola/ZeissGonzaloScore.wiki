ScoreFunciones
            Antes que nada aclarar que si bien se pueden usar las siguientes funciones con variables de tipo PlayerScore individuales, están pensadas para enviar arreglos de dichas variables Ej

                 PlayerScore * play[8];
	         for (int a = 0; a < sizeof(play) / sizeof(*play); a++)
	         {
		       play[a] = new PlayerScore("Juan", a, 60);
	         }

ScoreMax

            ScoreMax(PlayerScore *play);
            ScoreMax(*play);//Envia un puntero de arreglo y retorna el Score más alto 

ScoreMin

            ScoreMin(PlayerScore *play);
            ScoreMin(*play);//Envia un puntero de arreglo y retorna el Score más bajo

ScoreMaxId

            ScoreMaxId(PlayerScore *play);
            ScoreMaxId(*play);//Envia un puntero de arreglo y retorna el Id que tiene el Score más alto

ScoreMixId

            ScoreMinId(PlayerScore *play);
            ScoreMinId(*play);//Envia un puntero de arreglo y retorna el Id que tiene el Score más bajo

ResetScore

            ResetScore(PlayerScore *play, float num);
            ResetScore(*play, 0);//Pone el Score de todos los componentes de un arreglo en el float pasado