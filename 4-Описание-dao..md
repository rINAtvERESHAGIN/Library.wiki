package dao;

import org.apache.commons.lang3.builder.ToStringBuilder;

import javax.persistence.*;
import java.util.Set;

@Entity
@Table(name = "AUTHOR", schema = "java_books")
public class Author {
    private Set<Book> books;
    private long id;
    private String firstName;
    private String lastName;


    public Author(){

    }

    public Author(long id, String firstName, String lastName) {
        this.id = id;
        this.firstName = firstName;
        this.lastName = lastName;
    }

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ID", nullable = false, unique = true)
    public long getId() {
        return id;
    }

    public void setId(long id) {
        this.id = id;
    }

    @Column(name = "FIRST_NAME", nullable = false, unique = false)
    public String getFirstName() {
        return firstName;
    }

    public void setFirstName(String first_name) {
        this.firstName = first_name;
    }

    @Column(name = "LAST_NAME", nullable = false, unique = false)
    public String getLastName() {
        return lastName;
    }

    public void setLastName(String last_name) {
        this.lastName = last_name;
    }

    @OneToMany(fetch = FetchType.EAGER, mappedBy = "author")
    public Set<Book> getBooks() {
        return books;
    }

    public void setBooks(Set<Book>books) {
        this.books = books;
    }

    @Override
    public String toString() {
        return new ToStringBuilder(this)
                .append("books", books)
                .append("id",id)
                .append("firstName",firstName)
                .append("lastName",lastName)
                .toString();
    }
}
//---------------------------------------------------------------
package dao;

import org.apache.commons.lang3.builder.ToStringBuilder;

import javax.persistence.*;

@Entity
@Table(name = "BOOK", schema = "java_books")
public class Book {
    private Long authorId;
    private long id;
    private String name;
    private int price;
    private String reviews;
    private int rating;
    private Author author = null;
    private String genre;

    public Book(){

    }

    public Book(long id, String name, int price,  String reviews, int rating, Author author, long authorId, String genre) {
        this.id = id;
        this.name = name;
        this.price = price;
        this.reviews = reviews;
        this.rating = rating;
        this.author = author;
        this.authorId = authorId;
        this.genre = genre;
    }

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ID", nullable = false, unique = true)
    public long getId() {
        return id;
    }

    public void setId(long id) {
        this.id = id;
    }

    @Column(name = "NAME", nullable = false, unique = false)
    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    @Column(name = "PRICE", nullable = false, unique = false)
    public int getPrice() {
        return price;
    }

    public void setPrice(int price) {
        this.price = price;
    }

    @Column(name = "GENRE", nullable = false, unique = false)
    public String getGenre() {
        return genre;
    }

    public void setGenre(String genre) {
        this.genre = genre;
    }

    @Column(name = "REVIEWS", nullable = false, unique = false)
    public String getReviews() {
        return reviews;
    }

    public void setReviews(String reviews) {
        this.reviews = reviews;
    }

    @Column(name = "RATING", nullable = false, unique = false)
    public int getRating() {
        return rating;
    }

    public void setRating(int rating) {
        this.rating = rating;
    }

    @ManyToOne(fetch = FetchType.EAGER)
    @JoinColumn(name = "AUTHOR_ID", nullable = false)
    public Author getAuthor() {
        return author;
    }

    public void setAuthor(Author author) {
        this.author = author;
    }

    @Transient
    public Long getAuthorId() {
        return authorId;
    }

    public void setAuthorId(Long authorId) {
        this.authorId = authorId;
    }

    @Override
    public String toString() {
        return new ToStringBuilder(this)
                .append("id", id)
                .append("name",name)
                .append("reviews",reviews)
                .append("rating",rating)
                .append("price",price)
                .append("authorId",authorId)
                .append("genre", genre)
                .toString();
    }
}
