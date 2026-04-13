# ⚡ Smart Electricity Bill Calculator 

def calculate_energy_charge(units):
    slabs = [
        (100, 4.10),
        (100, 4.20),
        (200, 5.60),
        (200, 6.60),
        (float('inf'), 8.30)
    ]

    cost = 0
    remaining_units = units

    for slab_units, rate in slabs:
        if remaining_units <= 0:
            break
        used_units = min(remaining_units, slab_units)
        cost += used_units * rate
        remaining_units -= used_units

    return cost


def calculate_fixed_charge(connected_kw):
    if connected_kw <= 5:
        return connected_kw * 20
    elif connected_kw <= 10:
        return (5 * 20) + ((connected_kw - 5) * 30)
    else:
        return (5 * 20) + (5 * 30) + ((connected_kw - 10) * 40)


def calculate_rebate(units, fixed_charge, fppas_percent):
    capped_units = min(units, 400)
    energy_charge_400 = calculate_energy_charge(capped_units)

    rebate_energy = 0.5 * energy_charge_400 if units > 400 else 0
    rebate_fixed = 0.5 * fixed_charge
    rebate_fppas = 0.5 * (energy_charge_400 * (fppas_percent / 100))

    return rebate_energy + rebate_fixed + rebate_fppas


def calculate_total_bill(units, prev_energy, connected_kw, fppas_percent, duty_percent):
    energy_charge = calculate_energy_charge(units)
    fixed_charge = calculate_fixed_charge(connected_kw)

    fppas = prev_energy * (fppas_percent / 100)
    duty = (energy_charge + fppas) * (duty_percent / 100)
    cess = units * 0.10

    total_bill = energy_charge + fixed_charge + fppas + duty + cess
    rebate = calculate_rebate(units, fixed_charge, fppas_percent)

    net_bill = total_bill - rebate

    return energy_charge, fixed_charge, fppas, duty, cess, total_bill, rebate, net_bill


def main():
    print("⚡ Electricity Bill Calculator ⚡")

    units = float(input("Enter units: "))
    prev_energy = float(input("Previous energy charge: "))
    connected_kw = float(input("Connected load (kW): "))
    fppas_percent = float(input("FPPAS %: "))
    duty_percent = float(input("Duty %: "))

    result = calculate_total_bill(units, prev_energy, connected_kw, fppas_percent, duty_percent)

    print("\n------ BILL ------")
    print(f"Energy Charge : ₹{result[0]:.2f}")
    print(f"Fixed Charge  : ₹{result[1]:.2f}")
    print(f"FPPAS         : ₹{result[2]:.2f}")
    print(f"Duty          : ₹{result[3]:.2f}")
    print(f"Cess          : ₹{result[4]:.2f}")
    print(f"Total Bill    : ₹{result[5]:.2f}")
    print(f"Rebate        : ₹{result[6]:.2f}")
    print(f"✅ Net Bill     : ₹{result[7]:.2f}")


if __name__ == "__main__":
    main()