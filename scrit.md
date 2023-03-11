create database ArtesaniaColombia;

USE ArtesaniaColombia;

CREATE TABLE Producto
(
IdProducto INT primary key,
Cantidad int,
Nombre VARCHAR(30),
Calidad VARCHAR(60),
Referencia VARCHAR(30)
);

CREATE TABLE Insumo
(
IdInsumo INT primary key,
Cantidad int,
Garantia VARCHAR(30),
Factura VARCHAR(30)
);

CREATE TABLE Inventario
(
IdInventario INT primary key,
NumeroLote numeric(20),
Cantidad INT,
TotalProducto INT
);

CREATE TABLE TipoProducto
(
IdTipoProducto INT primary key,
Id int primary key,
Nombre varchar(30),
Marca varchar(20)
);

CREATE TABLE TipoDocumento
(
IdTipoDocumento INT primary key,
Nombre varchar(30),
Enlaces varchar(60),
Propietario varchar(30)
);

CREATE TABLE Cliente
(
IdCliente INT primary key,
Telefono numeric(20),
Dni DATE,
Correo VARCHAR(30)
);

CREATE TABLE Direccion
(
IdDirecciOn INT primary key,
Barrio varchar(30),
Localidad varchar(30),
CodigoPostal int,
Direccion varchar(30)
);

create table Factura
(
IdFactura INT primary key,
Garantia varchar(30),
Numerofactura varchar(30),
Nombrecliente varchar(30)
);