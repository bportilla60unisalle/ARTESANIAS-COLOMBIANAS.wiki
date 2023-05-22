CREATE DATABASE ArtesaniasDeColombia;

USE ArtesaniasDeColombia;

CREATE TABLE TipoDeDocumento (
  IdTipoDeDocumento INT NOT NULL AUTO_INCREMENT,
  Nombre VARCHAR(255) NOT NULL,
  Abreviatura VARCHAR(10) NOT NULL,
  PRIMARY KEY (IdTipoDeDocumento)
);


CREATE TABLE Direccion
(
	IdDireccion INT NOT NULL auto_increment,
    Localidad VARCHAR(30) NOT NULL,
    CodigoPostal VARCHAR(10) NOT NULL,
    Direccion VARCHAR (30) NOT NULL,
    Barrio VARCHAR (30) NOT NULL,
    Primary Key(IdDireccion)
);

CREATE TABLE TipoProducto
(
	IdTipoProducto INT NOT NULL auto_increment,
    Nombre VARCHAR(30) NOT NULL,
    Marca VARCHAR(20) NOT NULL,
    Primary Key(IdTipoProducto)
);

CREATE TABLE Cliente
(
	IdCliente INT NOT NULL auto_increment,
	Identificacion VARCHAR(30) NOT NULL,
    Nombre VARCHAR(50) NOT NULL,
    Apellidos VARCHAR(50) NOT NULL,
    Correo VARCHAR(50) NOT NULL,
    Telefono NUMERIC (20) NOT NULL,
    IdtipoDeDocumento INT NOT NULL , 
    IdDireccion INT NOT NULL,  
    Primary Key(IdCliente),
    Foreign Key (IdtipoDeDocumento) References TipoDeDocumento(IdTipoDeDocumento),
    Foreign Key (IdDireccion) References TipoProducto(IdTipoProducto)
);

CREATE TABLE Inventario
(
	IdInventario INT NOT NULL auto_increment,
    CantidadInsumos INT NOT NULL,
	NumeroLote  NUMERIC (20) NOT NULL,
    Primary Key(IdInventario)
);

CREATE TABLE Producto
(
	IdProducto INT NOT NULL auto_increment,
    Calidad VARCHAR(60) NOT NULL,
	Referencia VARCHAR(30) NOT NULL,
    Nombre VARCHAR(30) NOT NULL,
	PrecioProducto DECIMAL(30) NOT NULL,
	IdInventario INT NOT NULL ,
    IdTipoProducto INT NOT NULL ,
    Primary Key(IdProducto),
    Foreign Key (IdInventario) References Inventario(IdInventario),
    Foreign Key (IdTipoProducto) References Inventario(IdInventario)
);

CREATE TABLE Factura
(
	IdFactura INT NOT NULL auto_increment,
    NumeroDeFactura VARCHAR(30) NOT NULL,
    Garantia VARCHAR(200) NOT NULL,
    IdCliente INT NOT NULL ,
	IdProducto INT NOT NULL ,
    Primary Key(IdFactura),
    Foreign Key (IdCliente) References Cliente(IdCliente),
    Foreign Key (IdProducto) References Producto(IdProducto)
);

SET FOREIGN_KEY_CHECKS = 0; TRUNCATE TipoDeDocumento; TRUNCATE Direccion;

SET FOREIGN_KEY_CHECKS = 1;

/*TipoDeDocumento*/
insert into TipoDeDocumento (Nombre,Abreviatura) values ('Cédula de Ciudadanía','cc'); 
insert into TipoDeDocumento (Nombre,Abreviatura) values ('Tarjeta de identidad','ti'); 
insert into TipoDeDocumento (Nombre,Abreviatura) values ('Pasaporte','Past'); 
insert into TipoDeDocumento (Nombre,Abreviatura) values ('Cedula de extranjeria','ce');

/*Direccion*/
insert into Direccion (Localidad, CodigoPostal, Barrio, Direccion ) 
values ('Engativa','111031', 'Ciudadela', 'diagonal 86 20-10'); 
insert into Direccion (Localidad, CodigoPostal, Barrio, Direccion )
values ('Chapinero','110211', 'El paraiso', 'calle 57 30-47'); 
insert into Direccion (Localidad, CodigoPostal, Barrio, Direccion ) 
values ('Bosa','110711', 'Escocia', 'carrea 10b 62-14'); 
insert into Direccion (Localidad, CodigoPostal, Barrio, Direccion ) 
values ('Usme','110511', 'Doña liliana', 'carrea 5 sur 27-14');

/*TipoProducto*/
insert into TipoProducto (Nombre, Marca ) values ('Sombrero','El boyaquito'); 
insert into TipoProducto (Nombre, Marca ) values ('Ruhana','El rolo'); 
insert into TipoProducto (Nombre, Marca ) values ('Bufandas','El paisa'); 
insert into TipoProducto (Nombre, Marca ) values ('Alpargatas','Valencia');

/*Inventario*/
insert into Inventario (CantidadInsumos, NumeroLote ) values ('20','3059'); 
insert into Inventario (CantidadInsumos, NumeroLote ) values ('14','2578'); 
insert into Inventario (CantidadInsumos, NumeroLote ) values ('4','4578'); 
insert into Inventario (CantidadInsumos, NumeroLote ) values ('47','4785');

/*Cliente*/
INSERT INTO `artesaniasdecolombia`.`Cliente` (`IdCliente`, `Identificacion`, `Nombre`, `Apellidos`, `Correo`, `Telefono`, `IdtipoDeDocumento`, `IdDireccion`) VALUES ('01', '1001315155', 'Cristian', 'Raigoso', 'craigoso@gmail.com', '3208279131', '1', '1');
INSERT INTO `artesaniasdecolombia`.`Cliente` (`IdCliente`, `Identificacion`, `Nombre`, `Apellidos`, `Correo`, `Telefono`, `IdtipoDeDocumento`, `IdDireccion`) VALUES ('2', '1192743252', 'Ana', 'Gomez', 'agomez@gmail.com', '3058198221', '1', '4');
INSERT INTO `artesaniasdecolombia`.`Cliente` (`IdCliente`, `Identificacion`, `Nombre`, `Apellidos`, `Correo`, `Telefono`, `IdtipoDeDocumento`, `IdDireccion`) VALUES ('3', '51738059', 'Sofia', 'Ramirez', 'sramirez@gmail.com', '3204081438', '4', '1');
INSERT INTO `artesaniasdecolombia`.`Cliente` (`IdCliente`, `Identificacion`, `Nombre`, `Apellidos`, `Correo`, `Telefono`, `IdtipoDeDocumento`, `IdDireccion`) VALUES ('4', '1000712478', 'Laura', 'Rojas', 'lrojas@gmail.com', '3209460048', '3', '3');
INSERT INTO `artesaniasdecolombia`.`Cliente` (`IdCliente`, `Identificacion`, `Nombre`, `Apellidos`, `Correo`, `Telefono`, `IdtipoDeDocumento`, `IdDireccion`) VALUES ('5', '1008256934', 'Patricia', 'Ruiz', 'pruiz@gmail.com', '3108823272', '2', '2');
INSERT INTO `artesaniasdecolombia`.`Cliente` (`IdCliente`, `Identificacion`, `Nombre`, `Apellidos`, `Correo`, `Telefono`, `IdtipoDeDocumento`, `IdDireccion`) VALUES ('6', '1182762887', 'Henry', 'Pardo', 'hpardo@gmail.com', '3508756936', '4', '1');
INSERT INTO `artesaniasdecolombia`.`Cliente` (`IdCliente`, `Identificacion`, `Nombre`, `Apellidos`, `Correo`, `Telefono`, `IdtipoDeDocumento`, `IdDireccion`) VALUES ('7', '52845632', 'Jenny', 'Moreno', 'jmoreno@gmail.com', '3005612781', '3', '4');
INSERT INTO `artesaniasdecolombia`.`Cliente` (`IdCliente`, `Identificacion`, `Nombre`, `Apellidos`, `Correo`, `Telefono`, `IdtipoDeDocumento`, `IdDireccion`) VALUES ('8', '1193478693', 'Martha', 'Prado', 'mprado@gmail.com', '3138467692', '2', '1');
INSERT INTO `artesaniasdecolombia`.`Cliente` (`IdCliente`, `Identificacion`, `Nombre`, `Apellidos`, `Correo`, `Telefono`, `IdtipoDeDocumento`, `IdDireccion`) VALUES ('9', '1000894752', 'Maria', 'Castro', 'mcastro@gmail.com', '3185479356', '1', '3');
INSERT INTO `artesaniasdecolombia`.`Cliente` (`IdCliente`, `Identificacion`, `Nombre`, `Apellidos`, `Correo`, `Telefono`, `IdtipoDeDocumento`, `IdDireccion`) VALUES ('10', '1008364722', 'Mariana', 'Gutierrez', 'mgutierrez@gmail.com', '3204503690', '2', '4');

/*Producto*/
INSERT INTO `artesaniasdecolombia`.`Producto` (`IdProducto`, `Calidad`, `Referencia`, `Nombre`, `PrecioProducto`, `IdInventario`, `IdTipoProducto`) VALUES ('1', 'A1', '0001', 'Sombrero', '80000', '1', '1');
INSERT INTO `artesaniasdecolombia`.`Producto` (`IdProducto`, `Calidad`, `Referencia`, `Nombre`, `PrecioProducto`, `IdInventario`, `IdTipoProducto`) VALUES ('2', 'A1', '0002', 'Sombrero', '50000', '1', '1');
INSERT INTO `artesaniasdecolombia`.`Producto` (`IdProducto`, `Calidad`, `Referencia`, `Nombre`, `PrecioProducto`, `IdInventario`, `IdTipoProducto`) VALUES ('3', 'A1', '0003', 'Sombrero', '90000', '1', '1');
INSERT INTO `artesaniasdecolombia`.`Producto` (`IdProducto`, `Calidad`, `Referencia`, `Nombre`, `PrecioProducto`, `IdInventario`, `IdTipoProducto`) VALUES ('4', 'A1', '0004', 'Alpargatas', '30000', '3', '4');
INSERT INTO `artesaniasdecolombia`.`Producto` (`IdProducto`, `Calidad`, `Referencia`, `Nombre`, `PrecioProducto`, `IdInventario`, `IdTipoProducto`) VALUES ('5', 'A1', '0005', 'Ruhana', '60000', '4', '2');
INSERT INTO `artesaniasdecolombia`.`Producto` (`IdProducto`, `Calidad`, `Referencia`, `Nombre`, `PrecioProducto`, `IdInventario`, `IdTipoProducto`) VALUES ('6', 'A1', '0006', 'Bufanda', '10000', '2', '3');

/*Factura*/
INSERT INTO `artesaniasdecolombia`.`Factura` (`IdFactura`, `NumeroDeFactura`, `Garantia`, `IdCliente`, `IdProducto`) VALUES ('1', '001', '2 Meses', '5', '4');
INSERT INTO `artesaniasdecolombia`.`Factura` (`IdFactura`, `NumeroDeFactura`, `Garantia`, `IdCliente`, `IdProducto`) VALUES ('2', '002', '4 Meses', '2', '1');
INSERT INTO `artesaniasdecolombia`.`Factura` (`IdFactura`, `NumeroDeFactura`, `Garantia`, `IdCliente`, `IdProducto`) VALUES ('3', '003', '1 Mes', '10', '6');
INSERT INTO `artesaniasdecolombia`.`Factura` (`IdFactura`, `NumeroDeFactura`, `Garantia`, `IdCliente`, `IdProducto`) VALUES ('4', '004', '6 Meses', '7', '2');
INSERT INTO `artesaniasdecolombia`.`Factura` (`IdFactura`, `NumeroDeFactura`, `Garantia`, `IdCliente`, `IdProducto`) VALUES ('5', '005', '10 Meses', '1', '4');
INSERT INTO `artesaniasdecolombia`.`Factura` (`IdFactura`, `NumeroDeFactura`, `Garantia`, `IdCliente`, `IdProducto`) VALUES ('6', '006', '12 Meses', '3', '3');
INSERT INTO `artesaniasdecolombia`.`Factura` (`IdFactura`, `NumeroDeFactura`, `Garantia`, `IdCliente`, `IdProducto`) VALUES ('7', '007', '1 Mes', '6', '2');
INSERT INTO `artesaniasdecolombia`.`Factura` (`IdFactura`, `NumeroDeFactura`, `Garantia`, `IdCliente`, `IdProducto`) VALUES ('8', '008', '5 Meses', '4', '6');
INSERT INTO `artesaniasdecolombia`.`Factura` (`IdFactura`, `NumeroDeFactura`, `Garantia`, `IdCliente`, `IdProducto`) VALUES ('9', '009', '2 Meses', '9', '1');
INSERT INTO `artesaniasdecolombia`.`Factura` (`IdFactura`, `NumeroDeFactura`, `Garantia`, `IdCliente`, `IdProducto`) VALUES ('10', '010', '4 Meses', '8', '5');


