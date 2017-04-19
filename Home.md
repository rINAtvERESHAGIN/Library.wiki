Этап первый , описание приложения Библиотека.

Библиотека представляет собой приложение , где пользователь может найти литературу , автора , цену на 
указанную литературу , цены , оставить отзыв и поставить оценку данному произведению со своей точки зрения.
Осуществлять поиск по автору или литературе.

Этап второй , описание Баз данных.

Все присутствую две базы данных , которые согласуются по id-шнику , 
первая база содержит Имя Автора , Фамилия Автора , у каждое имя и фамилия имеют id-шник , 
пример 
Пользователь вводит Имя или Фамилию автора , имя или фамилия передает id этого автора второй таблице , где 
выводится список литературы по данному автору. 

Создания базы данных где указаны поля , длины , наименования полей.
package database;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.Statement;

public class DbTableCreator {

    public static void main(String[] args) {
        Connection c;
        Statement stmt;
        String sql;
        try {
            Class.forName("org.postgresql.Driver");
            c = DriverManager
                    .getConnection("jdbc:postgresql://localhost:5432/books",
                            "postgres", "9201");

            stmt = c.createStatement();

            sql = "CREATE SCHEMA IF NOT EXISTS JAVA_BOOKS ";
            stmt.executeUpdate(sql);

            sql = "CREATE TABLE IF NOT EXISTS JAVA_BOOKS.BOOK "
                    + " ( "
                    + " ID                      SERIAL PRIMARY KEY     NOT NULL, "
                    + " NAME                    VARCHAR(100)             NOT NULL, "
                    + " PRICE                   INT                    NOT NULL,  "
                    + " REVIEWS                 VARCHAR(500)              NOT NULL,"
                    + " RATING                  INT                    NOT NULL,"
                    + " AUTHOR_ID               INT                    NOT NULL,"
                    + " GENRE                   VARCHAR(50)              NOT NULL"
                    + " ) ";
            stmt.executeUpdate(sql);

            sql = "CREATE TABLE IF NOT EXISTS JAVA_BOOKS.AUTHOR "
                    + " ( "
                    + " ID                      SERIAL PRIMARY KEY     NOT NULL, "
                    + " FIRST_NAME                    VARCHAR(50)              NOT NULL, "
                    + " LAST_NAME                     VARCHAR(50)              NOT NULL "
                    + " ) ";
            stmt.executeUpdate(sql);

//            sql = "ALTER TABLE JAVA_BOOKS.BOOK "
//                    + " ADD CONSTRAINT FK_BOOK "
//                    + " FOREIGN KEY (AUTHOR_ID) REFERENCES JAVA_BOOKS.AUTHOR (ID) MATCH FULL "
//                    + " ";
//            stmt.executeUpdate(sql);

            stmt.close();
            c.close();
        } catch (Exception e) {
            e.printStackTrace();
            System.err.println(e.getClass().getName()+": "+ e.getMessage());
            System.exit(0);
        }
        System.out.println("База создана");
    }
}

Этап третий. 