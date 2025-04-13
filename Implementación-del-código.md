producto-service/
├── src/
│   ├── app.ts
│   ├── product.controller.ts
│   ├── product.model.ts
│   ├── product.routes.ts
│   └── __tests__/
│       └── product.test.ts
├── package.json
├── tsconfig.json
├── Dockerfile
└── products.json
***
import fs from 'fs';
import path from 'path';
import axios from 'axios';

interface Product {
    code: string;
    name: string;
    price: number;
    quantity: number;
    totalValue?: number;
}

const DATA_PATH = path.join(__dirname, '../../products.json');

class ProductModel {
    private products: Product[];

    constructor() {
        this.products = this.loadProducts();
    }

    private loadProducts(): Product[] {
        try {
            const data = fs.readFileSync(DATA_PATH, 'utf-8');
            return JSON.parse(data);
        } catch (error) {
            return [];
        }
    }

    private saveProducts() {
        fs.writeFileSync(DATA_PATH, JSON.stringify(this.products, null, 2));
    }

    private async calculateTotal(code: string, price: number, quantity: number): Promise<number> {
        try {
            const response = await axios.post('http://calculation-service:5000/calculate', {
                price,
                quantity
            });
            return response.data.total;
        } catch (error) {
            console.error('Error calling calculation service:', error);
            return price * quantity; // Fallback calculation
        }
    }

    public async create(product: Product): Promise<Product> {
        const existingProduct = this.products.find(p => p.code === product.code);
        if (existingProduct) {
            throw new Error('Product code already exists');
        }

        product.totalValue = await this.calculateTotal(product.code, product.price, product.quantity);
        this.products.push(product);
        this.saveProducts();
        return product;
    }

    public getByCode(code: string): Product | undefined {
        return this.products.find(p => p.code === code);
    }

    public async update(code: string, updates: Partial<Product>): Promise<Product | undefined> {
        const productIndex = this.products.findIndex(p => p.code === code);
        if (productIndex === -1) return undefined;

        const product = this.products[productIndex];
        const updatedProduct = { ...product, ...updates };

        if (updates.price || updates.quantity) {
            updatedProduct.totalValue = await this.calculateTotal(
                code,
                updates.price || product.price,
                updates.quantity || product.quantity
            );
        }

        this.products[productIndex] = updatedProduct;
        this.saveProducts();
        return updatedProduct;
    }

    public getAll(): Product[] {
        return [...this.products];
    }
}

export default new ProductModel();
***
import { Request, Response } from 'express';
import productModel from './product.model';

class ProductController {
    async createProduct(req: Request, res: Response) {
        try {
            const product = await productModel.create(req.body);
            res.status(201).json(product);
        } catch (error: any) {
            res.status(400).json({ error: error.message });
        }
    }

    async getProduct(req: Request, res: Response) {
        const product = productModel.getByCode(req.params.code);
        if (!product) {
            return res.status(404).json({ error: 'Product not found' });
        }
        res.json(product);
    }

    async updateProduct(req: Request, res: Response) {
        try {
            const updatedProduct = await productModel.update(req.params.code, req.body);
            if (!updatedProduct) {
                return res.status(404).json({ error: 'Product not found' });
            }
            res.json(updatedProduct);
        } catch (error: any) {
            res.status(400).json({ error: error.message });
        }
    }

    async getAllProducts(req: Request, res: Response) {
        const products = productModel.getAll();
        res.json(products);
    }
}

export default new ProductController();

***
 PASS  src/__tests__/product.test.ts
  Product Service
    Model Layer
      ✓ should create a new product (12 ms)
      ✓ should update product and recalculate total (4 ms)
      ✓ should handle calculation service failure (3 ms)
    API Endpoints
      ✓ POST /products - should create product (15 ms)
      ✓ GET /products/:code - should return product (5 ms)
      ✓ PUT /products/:code - should update product (6 ms)

***
============================= test session starts =============================
collected 5 items

tests/test_calculation.py::TestCalculationService::test_valid_calculation PASSED
tests/test_calculation.py::TestCalculationService::test_missing_fields PASSED
tests/test_calculation.py::TestCalculationService::test_negative_values PASSED
tests/test_calculation.py::TestCalculationService::test_non_numeric_input PASSED
tests/test_calculation.py::TestCalculationService::test_error_logging PASSED

============================== 5 passed in 0.15s =============================


      

