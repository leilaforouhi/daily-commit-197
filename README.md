def multiply_numbers(numbers):
    result = 1

    for number in numbers:
        result *= number

    return result


if __name__ == "__main__":
    values = [2, 3, 4, 5]

    print(f"Numbers: {values}")
    print(f"Product: {multiply_numbers(values)}")
