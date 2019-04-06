**ProductController.java**

    @RequestMapping("/viewProduct/{id}")

    public String viewProduct(@PathVariable int id, Model model) {
	
        Product product = productService.getProductById(id);

        model.addAttribute("product", product);

        return "viewProduct";
    }

**ProductService.java**

    public Product getProductById(int id) {

        return productDao.getProductById(id);
    }

**ProductDao.java**

    public Product getProductById(int id) {
		
		String sqlStatement = "select * from product where id=?";

		return jdbcTemplate.queryForObject(sqlStatement, new Object[] { id }, new RowMapper<Product>() {

			@Override
			public Product mapRow(ResultSet rs, int rowNum) throws SQLException {

				Product product = new Product();

				product.setId(rs.getInt("id"));
				product.setName(rs.getString("name"));
				product.setPrice(rs.getInt("price"));
				product.setCategory(rs.getString("category"));
				product.setManufacturer(rs.getString("manufacturer"));
				product.setUnitInStock(rs.getInt("unitInStock"));
				product.setDescription(rs.getString("description"));

				return product;
			}
		});
	}


**tiles.xml**

    <definition name="viewProduct" extends="base">
	    <put-attribute name="title" value="Product Detail page" />
	    <put-attribute name="body" value="/WEB-INF/views/viewProduct.jsp" />
    </definition>

**viewProduct.jsp**

    <%@ page language="java" contentType="text/html; charset=UTF-8"
	    pageEncoding="UTF-8"%>
    <%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
    <div class="container-wrapper">
	<div class="container">
		<div class="row">
			<div class="col-md-6">
				<h2>Product Detail</h2>
				<p>Here is the detail information of the product!</p>
				<c:set var="imageFilename"
					value="/resources/images/${product.name}.jpg" />
				<img src="<c:url value="${imageFilename}" />" alt="image"
					style="width: 80%" />
			</div>
			
			<div class="col-md-6">
				<h3>${product.name}</h3>
				<p>${product.description}</p>
				<p>${product.manufacturer}</p>
				<p>${product.category}</p>
				<p>${product.price}</p>
			</div>

		</div>
	</div>
</div>

**### 실행화면**
![](homework/src/main/webapp/resources/images/TV.jpg)# 



